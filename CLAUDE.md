# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`zodline` is a type-safe CLI parser built on Zod. Users declare commands, options, and positional args as Zod schemas; the library parses `process.argv`, validates against those schemas, and returns a fully-typed result. Zod is a peer dependency (v4); the library itself ships zero runtime dependencies.

## Commands

- **Build**: `npm run build` (tsc → `dist/`)
- **Watch build**: `npm run dev`
- **Test**: `npm test` (or `npm run test:run`) — Vitest, run once
- **Single test file**: `npx vitest run src/index.test.ts`
- **Single test by name**: `npx vitest run -t "<test name substring>"`
- **Watch tests**: `npx vitest`
- **Coverage**: `npm run test:coverage`
- **Lint/format check**: `npm run lint` (Prettier `--check`); **format**: `npm run fmt`
- **Run the example CLI**: `npm run build && node example.js greet --name World`

There is no ESLint; "lint" is Prettier only. `test:ui` requires the built dist.

## Architecture

Three source files under `src/`, all re-exported from `src/index.ts`:

- **`config.ts`** — the public builder API: `defineOptions`, `defineCommand`, `defineConfig`. These are thin identity/type-inference helpers that carry Zod generics through so consumers get inferred `options`/`args` types.
- **`types.ts`** — shared interfaces (`OptionsDefinition`, `CommandDefinition`, `DefineConfig`, `ProcessResult`) and the `ZodlineError` class. `ProcessResult` uses conditional types to infer `options`/`args` from a command's schemas.
- **`index.ts`** — the runtime: `processConfig` plus all internal parsing/validation/help helpers.

### Key design decision: `processConfig` does not run actions

`processConfig(config, argv)` returns `{ command, options, args }` — it does **not** invoke `command.action`. The caller is responsible for calling `await result.command.action(result.options, result.args)` (see `example.js`). Keep this separation; parsing and execution are intentionally decoupled.

### `processConfig` control flow (`index.ts`)

1. `parseFlags` splits argv into flags and positional args (collected under the `_` key). It runs twice: the first pass knows only the built-in boolean flags and finds the command, the second pass knows the boolean flags of that command (`resolveBooleanFlags`) and gives the flags and args that are used. When the second pass no longer names the same command, the first pass is kept (`parseFlagsOfCommand`).
2. Resolve the command name as the longest prefix of `_` that matches a command key (`findCommandName`), so a key like `config set` consumes two tokens. With no positional args: handle `--version`/`--help` (these call `process.exit(0)`), else fall back to `config.defaultCommand`, else show help and throw `ZodlineError`. With no match: show the help of the group named by `_[0]` (commands starting with `_[0] `, `process.exit(0)` on `--help`) or the full help, then throw `ZodlineError`.
3. Per-command `--help` calls `displayCommandHelp` and `process.exit(0)`.
4. `processCommandExecution` runs `validateOptions` (flags) and, if `command.args` is set, `command.args.parse(args)`. A command without `args` takes no positional args and throws `ZodlineError` for the first one.

Note that `processConfig` both throws (`ZodlineError`) **and** calls `process.exit(0)` on help/version paths — tests must account for both exit styles.

### Flag parsing rules (`parseFlags`)

- Long (`--flag`), short (`-f`), `--flag=value`, and `--flag value` forms.
- Short-flag clustering: `-abc` → three boolean flags `a`, `b`, `c`.
- A flag repeated multiple times collects its values into an array.
- A flag whose next arg is another flag (or is absent) becomes boolean `true`. For an option typed with `z.coerce` (not `z.coerce.boolean()`), `validateOptions` rejects that `true`, since coercion would turn it into a wrong value such as `1`.
- A lone `-` is never a flag (`isFlag`): directly after `--flag` or `-f` it is that flag's value, anywhere else a positional arg.
- A flag the command's schema types as `z.boolean()` takes no value (`resolveFlagValue`), and the same holds for its kebab-case form, its aliases, `--help` and `--version`. The words `true` and `false` stay its value, so `--yes false` still fails validation.
- A boolean flag before the command name is not known yet and takes the command name as its value.

### Options resolution pipeline (`validateOptions`)

Order matters: **unknown-option check → alias resolution → kebab→camel conversion → array normalization → missing-value check → `schema.parse`**.

- **Unknown options throw.** Any flag not in the schema (as camelCase or kebab-case), not an alias, and not `help`/`version` raises a `ZodlineError`. This holds even when a command has no options schema.
- **kebab-case ↔ camelCase**: users may pass `--android-max` for a schema key `androidMax`; camelCase wins if both are present (`resolveKebabCase`).
- **Array normalization**: a single value for an array-typed field is wrapped in an array before validation (`normalizeArrayFields`).
- **Missing values throw.** An option typed with `z.coerce` (or an array of such a type) whose value is the bare `true` of a flag without a value raises a `ZodlineError` (`validateCoercedOptionValues`). `z.coerce.boolean()` is left out, since `true` is a real value for it.

### Zod introspection (fragile — handle with care)

`isZodArrayType`, `isZodBooleanType`, `isZodCoercedType`, `extractDefaultValue`, and default-value formatting inspect Zod internals (`_def`, `constructor.name`, `_def.typeName`) and unwrap `ZodOptional`/`ZodDefault` wrappers manually. They deliberately check `constructor.name === 'ZodArray'` etc. because `instanceof` can fail across differing Zod instances. This code is tightly coupled to Zod's internal shape and is the most likely thing to break on a Zod upgrade — verify against the installed Zod v4 when touching it.

### Help output

Help/usage strings are printed with raw ANSI escape codes (e.g. `\x1b[36m`). Padding math in `displayHelp`/`displayCommandHelp` computes visible length excluding color codes — keep that in mind when editing alignment.

## Conventions

- Pure ESM (`"type": "module"`). Internal imports use explicit `.js` extensions (e.g. `from './types.js'`), required for ESM resolution even though sources are `.ts`.
- `tsconfig.json` is strict, including `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, and `noUnusedLocals/Parameters` — expect the compiler to reject unused bindings and implicit `undefined` access.
- Tests exercise `index.ts` end-to-end through `processConfig` rather than unit-testing internal helpers.
