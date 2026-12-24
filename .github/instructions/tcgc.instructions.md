---
applyTo: "packages/typespec-client-generator-core/**/*"
---

# @azure-tools/typespec-client-generator-core Development

These notes supplement the repo-level `.github/copilot-instructions.md` with conventions specific to TCGC (`packages/typespec-client-generator-core`). Reviewers regularly ask for code that reimplements existing TCGC mechanisms to be removed, so reuse what is already here.

## Build and lint

- Build with `pnpm --filter @azure-tools/typespec-client-generator-core build` (or `pnpm -r --filter "@azure-tools/typespec-client-generator-core..." build` if workspace dependencies changed). The build runs `gen-extern-signature` (regenerating `generated-defs/` from `lib/*.tsp`), `tsc -p tsconfig.build.json`, and `lint-typespec-library` (`tsp compile . --warn-as-error --import @typespec/library-linter --no-emit`).
- Lint with `pnpm --filter @azure-tools/typespec-client-generator-core lint` (`oxlint . --deny-warnings`).

## Testing

- **Always build before running Vitest.** The `createTester` fixtures in `test/tester.ts` load compiled JS from `dist/` via native imports, not `src/`. Run `pnpm --filter @azure-tools/typespec-client-generator-core build` after editing `src/` or `lib/` before running `pnpm --filter @azure-tools/typespec-client-generator-core test` (or targeted files such as `pnpm --filter @azure-tools/typespec-client-generator-core test -- test/decorators/client-name.test.ts`).
- Reuse the shared fixtures in `test/tester.ts` (`SimpleTester`, `SimpleTesterWithService`, `SimpleTesterWithVersionedService`, `AzureCoreTester`, `ArmTester`, `XmlTester`, `StreamsTester`, `createClientCustomizationInput`, `createSdkContextForTester`). Specs using `TypeSpec.Streams` require an explicit `@typespec/streams` import and `using TypeSpec.Streams;` (separate from `TypeSpec.Http.Streams`).
- Because `createTester` loads TCGC from `dist/`, integration tests that verify cache sharing must reuse the compiler-loaded library instance rather than mixing `src/` and `dist/` imports.
- Test linter rules with `createLinterRuleTester` backed by a `test/tester.ts` fixture, and do not assert `createSdkContext`-only errors inside `createLinterRuleTester` (it runs only the rule).
- `createLinterRuleTester` bypasses compiler `#suppress` filtering; test `#suppress` behavior with `Tester.diagnose(...)` (or `compileAndDiagnose`) and the rule enabled in `compilerOptions.linterRuleSet`.
- Omit redundant tests for standard decorator scope precedence.

## Decorators and scopes

- Store and read scoped decorator data with `setScopedDecoratorData` and `getScopedDecoratorData`, and normalize legacy string vs. `DecoratorOptions` bags with `normalizeScope` (`src/internal-utils.ts`). Don't add `useStateMap`, a custom scope parser, a declaration array, or new scope-resolution logic.
- Let standard scope precedence handle repeated or overlapping declarations instead of adding a decorator-specific duplicate diagnostic.
- Decorator scopes are case-sensitive and match literally: use `"javascript"` (not `"typescript"`) for `typespec-ts`, and `"csharp"` (not `"dotnet"`) for C#.
- For `@clientInitialization`, reuse `isClientInitializationOptionsBag` (`src/internal-utils.ts`) to detect an options bag; a `scope` property on a legacy raw client-parameters model is a client parameter, not an emitter selector.
- For metadata-only decorators that emitters opt into, keep the decorator a no-op so emitters request `DecoratorInfo[]` via `createSdkContext`'s `additionalDecorators` (filtered by `getTypeDecorators`). Keep SDK model-ref discovery narrowly scoped (such as `@clientOption`) so unrelated decorator arguments do not pull unprojected/pre-mutation types into `sdkPackage`.
- Enum references in `valueof` decorator options arrive as `EnumValue` objects; inspect `.value` to preserve member identity rather than comparing serialized names.

## State, caching, and type pipeline

- Put caches and per-run state on `TCGCContext` (`src/context.ts` / `src/interfaces.ts`), next to the existing caches. Don't add module-level or multi-layer caches.
- Manage caches inside the resolving helper and check `.has()` when `undefined` is a valid cached result so diagnostic-emitting helpers (such as LRO metadata resolvers) do not duplicate diagnostics on repeated calls.
- Resolve decorator data in the existing pass that already handles the relevant type (for example `handleAllTypes` / `updateTypesFromOperation` in `src/types.ts`) and consume that cache during method construction (`src/methods.ts`) rather than adding another iteration over methods or properties.
- Key versioned or template state on semantic `Type` objects (and read `DecoratorApplication.args[].value`) rather than AST nodes, because TypeSpec template instances reuse declaration and decorator AST nodes.
- Propagate `UsageFlags` and `Access` in `src/types.ts` (`updateUsageOrAccess` / `updateTypesFromOperation`) for all method, LRO result, and `finalStep` response models.
- `$onValidate` (`src/validate.ts`) and linter rules create `TCGCContext` with `{ mutateNamespace: false }`; any check that depends on an emitter's configured `api-version` or versioning projection must run in `createSdkContext`, not in `$onValidate` or a linter rule.
- Use `getLibraryName` (`src/public-utils.ts`) for resolved SDK names (`@clientName`, `@friendlyName`, and concrete template-instance names), and preserve `isExactName` (from `exact()`) across types and unions.

## Diagnostics and linter rules

- Report structural invalidity as TCGC validation errors (`src/lib.ts`, `src/validations/`), and put valid-but-discouraged compatibility overrides or style guidelines in suppressible linter rules (`src/rules/`, `src/linter.ts`) as warnings.
- Don't add a feature-specific diagnostic when a shared validation already covers the case (for example `createDuplicateClientNameDiagnostic` in `src/validations/diagnostics.ts` for `duplicate-client-name` and C#'s `duplicate-client-name-warning`). If the shared check misses a case, extend it.
- Reuse TCGC semantic resolvers in linter rules rather than reimplementing resolution logic, and use compiler helpers such as `walkPropertiesInherited`, `isRecordModelType`, and `isArrayModelType` instead of hand-written walks or name checks.
- Register every new linter rule in `src/linter.ts` (and `best-practices:csharp` if C#-specific), add it to `packages/typespec-azure-rulesets/src/rulesets/client-sdk.ts`, and update `packages/typespec-azure-rulesets/test/validate-rules-defined.test.ts` and `test/linter-registration.test.ts` as needed.

## Public surface and browser compatibility

- Keep `src/` browser-safe without unconditional `node:*` imports; TCGC's shared decorator graph is bundled by `packages/typespec-azure-playground-website`.
- Do not export internal helpers (such as `AllScopes`) from `src/index.ts` (`test/public-entry-point.test.ts` guards the public entry point).

## Documentation and design docs

- Diagnostic and linter rule source docs live in `src/diagnostics/<code>.md` and `src/rules/<name>.md`, linked via `fileRef.fromPackageRoot(...)` in `src/lib.ts` and each rule file. Match neighboring docs (for example `## Impact` and `## How to Fix` for diagnostics; `#### ❌ Incorrect`, `#### ✅ Correct`, `## Impact`, and optional `## Suppression`—without a `Severity` section—for rules) and do not hard-wrap Markdown lines.
- Run `pnpm --filter @azure-tools/typespec-client-generator-core regen-docs` after changing decorators, emitter options, rules, or diagnostics. Generated `website/src/content/docs/docs/libraries/typespec-client-generator-core/reference/{decorators,emitter,linter,data-types,index}.*` files are tracked in git, whereas generated `rules/` and `reference/diagnostics/` pages are gitignored and rebuilt by `build:web`.
- Design docs in `design-docs/` record only final design decisions; omit discussions, alternatives considered, and open questions.

## Before committing

- Review the diff and ask, for each new function, type, or diagnostic: does TCGC or the compiler already provide this? If you're unsure, say so in the PR description rather than introducing a new mechanism.
