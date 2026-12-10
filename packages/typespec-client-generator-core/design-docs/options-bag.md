# Operation Options Bag Configuration and Naming

Tracks [Azure/typespec-azure#2370](https://github.com/Azure/typespec-azure/issues/2370): configuring operation options bag generation and customizing synthesized options bag names in TCGC.

## Background and Problem Statement

By default, TCGC flattens spread parameters into individual `SdkMethodParameter` entries on `SdkServiceMethod.parameters` ("spread is spread") and does not model emitter-synthesized operation options bags. Each language emitter currently decides independently whether to synthesize an operation options bag and how to name it:

| Language | Current Default Behavior | Default Naming Pattern |
| --- | --- | --- |
| Go (`typespec-go`) | Always synthesizes an options struct per operation (`method.optionalParamsGroup`) | `<ClientPrefix><MethodName>Options` (or `<MethodName>Options` with `single-client`) |
| TypeScript (`typespec-ts`) | Always synthesizes an options interface per operation extending `OperationOptions` | `<GroupPrefix><MethodName>OptionalParams` |
| Rust (`typespec-rust`) | Synthesizes an options struct per operation carrying optional parameters and `ClientMethodOptions` | `<ClientName><MethodName>Options` |
| Java (`typespec-java`) | Uses flat positional parameters and overloads by default | Emitter-defined when opted in (e.g., `<MethodName>Options`) |
| C# (`typespec-csharp`) | Uses positional optional parameters on convenience methods (`RequestOptions` on protocol methods) | Emitter-defined when opted in (e.g., `<MethodName>Options`) |
| Python (`typespec-python`) | Uses native keyword-only parameters (`*, param=...`) and does not generate options bag classes | N/A |

Because these options bag types are synthesized by emitters rather than declared as TypeSpec `model` types, spec authors currently face two gaps:

1. **No way to rename an operation's options bag**: Authors cannot attach `@clientName` to a synthesized options bag to preserve GA backward compatibility in brownfield SDKs, avoid collisions with service models, or simplify verbose auto-generated names (such as `WidgetsClientListByResourceGroupOptions`).
2. **No way to opt in or opt out of options bag generation**: For languages that emit flat parameters by default (such as Java), authors cannot declare at the namespace, interface, or operation level that operations should bundle optional parameters into an options bag using the emitter's default naming strategy.

### Why Existing TCGC Mechanisms Are Insufficient

- **`@clientName` on the `Operation`**: Renames the method itself rather than the options bag independently, changing both the method name and the derived options bag name together.
- **`@override` with a custom `model`**: Forces authors to manually declare and maintain every parameter property inside a separate TypeSpec model, breaking automatic propagation when new optional parameters are added in later API versions. More importantly, `@override` produces a regular `SdkModelType` parameter on `method.parameters`, not the emitter's native operation options bag; in Go, TypeScript, and Rust this creates a double-wrapped options bag (a custom parameter group nested inside or alongside the synthesized options type) and does not integrate with SDK core options (`OperationOptions`, `ClientMethodOptions`, LRO `updateIntervalInMs`). `@override` remains the right tool when authors intentionally want to share one explicit options model across multiple operations or group required parameters into a struct.
- **`@clientOption` (experimental escape hatch)**: Always emits a warning requiring `#suppress`, exposes no typed contract on `SdkServiceMethod`, and bypasses TCGC cascading, scope resolution, and duplicate-name validation.

## Goals and Non-Goals

### Goals

- Let spec authors opt in to or opt out of operation options bag generation at the `Namespace`, `Interface`, or `Operation` level, scoped to specific language emitters via `DecoratorOptions`.
- Let spec authors override the synthesized options bag type name for a specific `Operation`, including `exact(...)` support to preserve exact casing.
- Preserve `SdkServiceMethod.parameters` and `SdkHttpOperation` wire parameter mappings unchanged so existing emitters do not break or double-wrap options bags.
- Reuse existing TCGC infrastructure (`DecoratorOptions`, `setScopedDecoratorData`, `getScopedDecoratorData`, `normalizeExactName`, `unsupported-scope`, and `duplicate-client-name`).

### Non-Goals

- Sharing a single synthesized options bag type across multiple operations, or moving required parameters into an options bag. Use `@override` with an explicit TypeSpec model (and `@clientName` on that model) for those cases.
- Modeling emitter-specific runtime options inside TCGC (such as `OperationOptions`, `ClientMethodOptions`, `RequestContext`, `abortSignal`, or `updateIntervalInMs`). Emitters continue to own runtime fields.
- Standardizing one cross-language default naming pattern across emitters. When `name` is omitted, each emitter keeps its own idiomatic naming convention (`...Options`, `...OptionalParams`, client prefixes, etc.).

## Proposed TypeSpec API

Introduce a new `@optionsBag` decorator in `Azure.ClientGenerator.Core` backed by a typed options model that extends `DecoratorOptions`:

```typespec
namespace Azure.ClientGenerator.Core;

/**
 * Configuration for operation options bag generation and naming.
 *
 * Inherits `scope` from `DecoratorOptions` so `options.scope` selects which language emitters
 * the configuration applies to.
 */
model OptionsBagConfig extends DecoratorOptions {
  /**
   * Whether to generate an operation options bag for the target operation(s).
   * Defaults to `true` when `@optionsBag` is applied.
   * Set to `false` to opt an operation or interface out of an enclosing namespace or interface setting.
   */
  enabled?: boolean;

  /**
   * Explicit type name for the operation's synthesized options bag (for example `"MyOperationOptions"`).
   * Supports `exact("...")` to prevent emitter casing transformations.
   * Valid only when targeting an `Operation`.
   */
  name?: string;
}

extern dec optionsBag(
  target: Operation | Interface | Namespace,
  options?: valueof OptionsBagConfig
);
```

### Why `OptionsBagConfig extends DecoratorOptions`

Issue #2370 originally sketched `@@optionBag(target, "", "java")` with an empty string `""` sentinel for default naming. Using `options?: valueof OptionsBagConfig` where `OptionsBagConfig extends DecoratorOptions` aligns with TCGC's typed decorator options policy (see [decorator-options-migration.md](./decorator-options-migration.md)) and provides three concrete advantages:

- **No sentinel empty strings or empty `#{}` objects**: Because TypeSpec does not allow skipping an optional positional argument, a separate `(target, options?, scope?)` signature would force callers to write `@@optionsBag(MyNamespace, #{}, "java")`. Extending `DecoratorOptions` lets callers write `@@optionsBag(MyNamespace, #{ scope: "java" })`.
- **Automatic scope handling and linting**: Passing `options` directly to `setScopedDecoratorData` works with existing `normalizeScope(options)` logic, and TCGC's `unsupported-scope` linter rule already inspects any TCGC decorator parameter named `options` for a `scope` property without changes.
- **Evolvable**: Future optional settings (for example, overriding the options parameter name or documentation) can be added to `OptionsBagConfig` without breaking existing callers.

### Authoring Examples

```typespec
import "@azure-tools/typespec-client-generator-core";

using Azure.ClientGenerator.Core;

// 1. Enable options bag generation for the entire namespace in Java using Java's default naming strategy.
@@optionsBag(MyNamespace, #{ scope: "java" });

// 2. Enable options bag generation for a single operation in Rust using Rust's default naming strategy.
@@optionsBag(MyNamespace.myOperation, #{ scope: "rust" });

// 3. Rename the operation's options bag explicitly in Go.
@@optionsBag(MyNamespace.myOperation, #{ name: "MyOperationOptions", scope: "go" });

// 4. Rename the operation's options bag with exact casing preserved across all supporting languages.
@@optionsBag(MyNamespace.myOperation, #{ name: exact("MyOperation_Options") });

// 5. Enable options bags for a namespace in Java, but opt out one simple operation.
@@optionsBag(MyNamespace, #{ scope: "java" });
@@optionsBag(MyNamespace.ping, #{ enabled: false, scope: "java" });

// 6. Enable options bag for all languages inline on an operation.
@optionsBag
op listWidgets(@query filter?: string, @query top?: int32): Widget[];
```

## TCGC Type Graph Design

### Interface Changes

Add an optional `optionsBag` property to `SdkServiceMethodBase<TServiceOperation>` in `packages/typespec-client-generator-core/src/interfaces.ts`:

```ts
/**
 * Customization metadata for an operation's emitter-synthesized options bag.
 */
export interface SdkMethodOptionsBag {
  /**
   * Whether the spec explicitly enabled (`true`) or disabled (`false`) options bag generation
   * for this method.
   */
  enabled: boolean;

  /**
   * Explicit custom type name for the options bag, when provided via `@optionsBag`.
   * Undefined when the emitter should use its own default naming strategy.
   */
  name?: string;

  /**
   * Whether `name` was set via `exact(...)` and must be preserved as-is without emitter casing
   * transformations.
   */
  isExactName: boolean;
}
```

```ts
interface SdkServiceMethodBase<
  TServiceOperation extends SdkServiceOperation,
> extends DecoratedType {
  // ... existing properties ...

  /**
   * Operation options bag customization from `@optionsBag`.
   * Undefined when no `@optionsBag` decorator applies to this method (emitters use their default behavior).
   */
  optionsBag?: SdkMethodOptionsBag;
}
```

Placing `optionsBag` on `SdkServiceMethodBase` automatically covers all four method kinds: `SdkBasicServiceMethod`, `SdkPagingServiceMethod`, `SdkLroServiceMethod`, and `SdkLroPagingServiceMethod`.

### Why Metadata-Only Instead of Mutating `method.parameters`

This design intentionally keeps `method.parameters` and `operation.*.methodParameterSegments` unchanged and exposes `optionsBag` as metadata on the method:

1. **Zero breaking changes for existing emitters**: Go, TypeScript, and Rust already partition `method.parameters` into required positional parameters and optional options-bag fields, and map HTTP parameters via `methodParameterSegments`. Wrapping optional parameters into a synthetic `SdkModelType` inside `method.parameters` would break existing `methodParameterSegments` handling and risk double-wrapping options bags.
2. **Handles operations with zero optional parameters**: Go, TypeScript, and Rust still generate an options bag type (such as `WidgetsClientDeleteOptions` or `WidgetsDeleteOptionalParams`) even when an operation has no optional service parameters, and users still need to rename that type. A metadata-only property handles zero-optional-parameter operations naturally without injecting an empty synthetic model parameter.
3. **Avoids polluting `SdkPackage.models`**: An operation options bag is not a wire-serializable model and mixes query, header, cookie, optional body, and emitter-native runtime fields. Keeping it out of `SdkPackage.models` avoids adding new `UsageFlags` filtering requirements to every emitter.
4. **No `tcgc-output.yaml` churn**: When `@optionsBag` is not used, `optionsBag` is `undefined` (omitted from serialized output), leaving existing snapshots untouched.

### Example `tcgc-output.yaml` Output

When `@@optionsBag(MyNamespace, #{ scope: "java" })` applies (default naming):

```yaml
methods:
  - kind: basic
    name: myOperation
    optionsBag:
      enabled: true
      isExactName: false
```

When `@@optionsBag(MyNamespace.myOperation, #{ name: "MyOperationOptions", scope: "go" })` applies:

```yaml
methods:
  - kind: basic
    name: myOperation
    optionsBag:
      enabled: true
      name: MyOperationOptions
      isExactName: false
```

When `@@optionsBag(MyNamespace.ping, #{ enabled: false, scope: "java" })` overrides a namespace default:

```yaml
methods:
  - kind: basic
    name: ping
    optionsBag:
      enabled: false
      isExactName: false
```

## Resolution Semantics and Edge Cases

### State Storage and Scope Precedence

Following TCGC conventions in `.github/instructions/tcgc.instructions.md`, `@optionsBag` stores its fields with `setScopedDecoratorData` and reads them with `getScopedDecoratorData` using two separate state symbols (`optionsBagEnabledKey` and `optionsBagNameKey`), matching `@clientServiceAudience`:

- When `@optionsBag` is applied, `enabled` defaults to `options?.enabled ?? true` and is recorded in `optionsBagEnabledKey` under `options?.scope`.
- When `options?.name` is provided (and valid), the raw name string (preserving any `exact(...)` marker) is recorded in `optionsBagNameKey` under `options?.scope`.
- Standard TCGC scope precedence handles overlapping or negated scopes (for example `"!csharp"`, `"go, rust"`, or a language-specific call overriding an unscoped call).

Storing `enabled` and `name` separately ensures that scoped declarations compose cleanly. For example:

```typespec
@@optionsBag(MyNamespace.myOp, #{ name: "CustomOptions" });
@@optionsBag(MyNamespace.myOp, #{ enabled: false, scope: "csharp" });
```

- For `go`, `javascript`, `rust`, and `java`: `enabled` resolves to `true` and `name` resolves to `"CustomOptions"`.
- For `csharp`: `enabled` resolves to `false`, so `optionsBag` resolves to `{ enabled: false, isExactName: false }` and `name` is omitted because the options bag is disabled.

### Cascading Hierarchy (`Operation` > `Interface` > `Namespace`)

`enabled` cascades down the declaration hierarchy in the same order as `@convenientAPI` and `@protocolAPI` (`getConvenientOrProtocolValue` in `src/decorators.ts`):

1. Direct `@optionsBag` on the `Operation`.
2. Direct `@optionsBag` on `operation.interface` (if the operation belongs to an interface).
3. Direct `@optionsBag` on `operation.namespace`, walking parent namespaces outward to the root namespace.
4. If still unset and the operation was created via `op foo is Source.foo` (`operation.sourceOperation`), repeat the lookup on `sourceOperation`.

`name` does **not** cascade from `Interface` or `Namespace` because `name` is only valid on `Operation` targets. `name` checks the `Operation` directly and falls back to `operation.sourceOperation` if unset.

If neither `enabled` nor `name` resolves for the active emitter scope, `SdkServiceMethod.optionsBag` is `undefined`.

### Resolution Pass

`optionsBag` is resolved inside `getSdkBasicServiceMethod` (`src/methods.ts`) during the existing method-construction pass, without adding a separate traversal over clients or methods.

### Interaction with Other TCGC Decorators

- **`@clientLocation` and `@client`**: Resolution follows the operation's declaration hierarchy (consistent with `@convenientAPI` and `@overrideApiVersion`). For explicit client namespaces defining `op foo is MyService.foo`, placing `@@optionsBag(MyClient, #{ scope: "java" })` on the client namespace or interface applies to `foo` because `foo` is declared inside `MyClient`.
- **`@override` and parameter transformation functions (`replaceParameter`, `removeParameter`, `addParameter`, `reorderParameters`)**: `@optionsBag` is read from the target service operation while `method.parameters` reflects the overridden signature. If `@override` introduces an explicit `SdkModelType` parameter (for example, a shared parameter group model), that model remains a normal `SdkMethodParameter` and is renamed via `@clientName` on the model itself, not via `@optionsBag`.
- **`@access("internal")`**: When `isExactName` is `false`, emitters that encode visibility in casing (such as Go's unexported `camelCase` structs for internal methods) apply their visibility casing rules to `optionsBag.name`. When `isExactName` is `true` (via `exact(...)`), emitters preserve `optionsBag.name` verbatim.
- **LRO and Paging operations**: Because `optionsBag` lives on `SdkServiceMethodBase`, it applies uniformly to basic, paging, LRO, and LRO-paging methods. For paging operations with a separate `nextLinkOperation`, `@optionsBag` on the primary operation applies to that primary method's options bag.
- **`exact(...)`**: `options.name` is normalized with `normalizeExactName()`, setting `isExactName: true` when wrapped in `exact(...)` and `false` otherwise.

## Validation and Diagnostics

| Diagnostic | Severity | Trigger Condition | Runtime Behavior |
| --- | --- | --- | --- |
| `invalid-options-bag` (`nameOnNonOperation`) | `warning` (or `error`, see Open Questions) | `name` is specified when `@optionsBag` targets a `Namespace` or `Interface` | Ignore `name`; still apply `enabled` |
| `invalid-options-bag` (`nameWhenDisabled`) | `warning` | Both `enabled: false` and `name` are specified in the same `@optionsBag` call | Ignore `name`; apply `enabled: false` |
| `invalid-options-bag` (`emptyName`) | `warning` | `name` is empty (`""`) or whitespace-only (including `exact("")`) | Ignore `name`; still apply `enabled` |
| `duplicate-client-name` (existing) | `error` | An explicit `optionsBag.name` collides with another type (`SdkModelType`, `SdkEnumType`, `SdkUnionType`, `SdkClientType`) or another explicit `optionsBag.name` in the same namespace | Reported by extending TCGC's existing duplicate-name validation |
| `unsupported-scope` (existing linter rule) | `warning` | `options.scope` contains an unsupported language identifier | Handled automatically because the decorator parameter is named `options` and carries `scope` |

## Emitter Adoption Guide

When an emitter generates an operation options bag, the parameters placed in the bag remain emitter-determined following Azure SDK guidelines: optional method parameters (`param.optional && !param.onClient`) plus language-native runtime/pipeline options. Required method parameters remain positional.

| Emitter | When `method.optionsBag` is `undefined` | When `enabled === true` and `name` is unset | When `enabled === true` and `name` is set | When `enabled === false` |
| --- | --- | --- | --- | --- |
| Go (`typespec-go`) | Existing default (`<Prefix><Method>Options` in `tcgcadapter/clients.ts`) | Same as default | Use `optionsBag.name` (applying `ensureNameCase(name, sdkMethod.access === "internal")` unless `isExactName` is `true`) | No-op (Go Azure SDK guidelines always require an options struct parameter on every client method) |
| TypeScript (`typespec-ts`) | Existing default (`<Prefix><Operation>OptionalParams` in `modular/helpers/operation-helpers.ts`) | Same as default | Use `optionsBag.name` (applying `normalizeName(name, NameType.Interface)` unless `isExactName` is `true`) | No-op (TS modular always generates an `OptionalParams` interface extending `OperationOptions`) |
| Rust (`typespec-rust`) | Existing default | Generate options struct using Rust's default `<Client><Method>Options` naming | Use `optionsBag.name` (applying Rust type casing unless `isExactName` is `true`) | Omit options struct if Rust supports opt-out; otherwise no-op |
| Java (`typespec-java`) | Existing default (flat parameters / overloads) | Generate options bag class for optional parameters using Java's default naming (`<Method>Options`) | Generate options bag class named `optionsBag.name` (applying PascalCase unless `isExactName` is `true`) | Generate flat parameters (overrides enclosing namespace/interface `@optionsBag`) |
| C# (`typespec-csharp`) | Existing default (positional optional parameters) | Generate convenience options bag (where supported) using C#'s default naming | Generate convenience options bag named `optionsBag.name` (applying PascalCase unless `isExactName` is `true`) | Generate flat parameters (overrides enclosing namespace/interface `@optionsBag`) |
| Python (`typespec-python`) | Existing default (keyword-only args) | Ignored (Python uses native keyword arguments) | Ignored | Ignored |

## Client-Level Options Bags (`SdkClientInitializationType`)

Client initialization options bags (such as `MyServiceClientOptions` or `MyServiceClientOptionalParams`) are distinct from operation options bags and are already represented in TCGC by `SdkClientInitializationType`, which has `name`, `isGeneratedName`, and `isExactName`.

Two small gaps exist in TCGC today (`src/clients.ts`):

1. When `@clientInitialization({ parameters: MyParams })` is used, `createSdkClientInitializationType` reads `initializationOptions.parameters.name` directly instead of `getLibraryName(context, initializationOptions.parameters)` and never propagates `isExactName`, so `@clientName` on `MyParams` does not rename `SdkClientInitializationType`.
2. When a client has no custom elevated parameters, authors cannot rename `SdkClientInitializationType.name` without defining a dummy empty `parameters` model.

Because `@optionsBag` on a `Namespace` or `Interface` means "configure operation options bags for operations in this container", client options bag renaming should **not** be overloaded onto `@optionsBag`. Instead, it can be addressed as a clean companion enhancement on `@clientInitialization`:

- Honor `@clientName` (and `exact(...)`) on `ClientInitializationOptions.parameters` in `createSdkClientInitializationType`.
- Optionally add an `optionsName?: string` field on `ClientInitializationOptions` to rename `SdkClientInitializationType.name` directly without requiring a `parameters` model. Using `optionsName` (rather than `name`) avoids any ambiguity with `isClientInitializationOptionsBag` in `src/internal-utils.ts` for legacy raw parameter models that happen to define an ordinary client parameter named `name: string`.
- Update emitters that currently ignore `client.clientInitialization.name` when `isGeneratedName === false` (for example, `typespec-go`'s `go.newClientOptions` and `typespec-ts`'s `${getClassicalClientName(client)}OptionalParams`) to honor `client.clientInitialization.name` when `isGeneratedName === false`.

## Alternatives Considered

### Decorator Naming

- **`@optionsBag` (Recommended)**: Matches Azure SDK and TypeSpec terminology ("options bag" as used in Issue #2370's title and `decorator-options-migration.md`), avoids colliding visually with the existing experimental `@clientOption` decorator, and unambiguously refers to synthesized options bags.
- **`@optionBag`**: Directly matches the sketch in Issue #2370's body, but uses singular `option` instead of the standard plural `options` (`ClientOptions`, `OperationOptions`, `DecoratorOptions`, `...Options`).
- **`@operationOptions`**: Avoids the colloquial term "bag", but can be misread as general operation-level metadata options rather than specifically the synthesized options bag parameter type.

### Decorator Signature

- **`options?: valueof OptionsBagConfig` where `OptionsBagConfig extends DecoratorOptions` (Recommended)**: Cleanest syntax for all use cases, avoids `""` sentinels and empty `#{}` objects, and integrates natively with `normalizeScope` and `unsupported-scope`.
- **Positional `(target, name: valueof string, scope?: valueof DecoratorOptions | string)` (Issue #2370 sketch)**: Requires passing `""` whenever default naming is wanted (especially awkward on `Namespace`/`Interface` targets where a name is never valid) and cannot easily evolve with `enabled: false` or future settings.
- **Two-argument `(target, options?: valueof OptionsBagConfig, scope?: valueof DecoratorOptions | string)`**: Forces callers to write `@@optionsBag(MyNamespace, #{}, "java")` when only enabling with a language scope because TypeSpec cannot omit a middle optional parameter.

### Always Generating a Default `name` in TCGC

- **Leave `optionsBag.name` `undefined` unless explicitly overridden (Recommended)**: Every language has a different default naming convention (for example, Go's `<Client><Method>Options` with `single-client` and visibility rules vs. TypeScript's `<Group><Method>OptionalParams` vs. Java's `<Method>Options`). Generating a single default name in TCGC would force emitters to ignore it whenever `isGeneratedName === true`.

## Open Questions

1. **Final decorator identifier**: Confirm whether the team prefers `@optionsBag` or `@optionBag` (matching Issue #2370's sketch).
2. **Severity of `name` on `Namespace` / `Interface`**: Should passing `name` on a `Namespace` or `Interface` emit an `error` or a `warning`? A `warning` that ignores `name` matches TCGC's pattern for `empty-client-name` and `client-location-conflict`, while an `error` prevents silent misconfiguration earlier.
3. **`enabled: false` on always-options-bag emitters (Go, TypeScript)**: Should Go and TypeScript silently treat `enabled: false` as a no-op, or should TCGC/emitters report a warning when a spec explicitly sets `enabled: false` for a language whose SDK guidelines forbid omitting operation options?
4. **Scope of client options bag renaming**: Should the companion `ClientInitializationOptions` improvement (`@clientName` on `parameters` + optional `optionsName`) be implemented alongside #2370 or tracked in a separate follow-up issue?

## Implementation Plan

### Phase 1: TCGC Core

1. Declare `OptionsBagConfig` and `extern dec optionsBag` in `lib/decorators.tsp` and regenerate extern signatures (`pnpm gen-extern-signature`).
2. Implement `$optionsBag` and `getMethodOptionsBag` in `src/decorators.ts` using `setScopedDecoratorData` / `getScopedDecoratorData` and `normalizeExactName`.
3. Add `SdkMethodOptionsBag` and `optionsBag?: SdkMethodOptionsBag` on `SdkServiceMethodBase` in `src/interfaces.ts`, and populate it in `getSdkBasicServiceMethod` (`src/methods.ts`).
4. Add `invalid-options-bag` diagnostics (with diagnostic docs under `src/diagnostics/`) and extend `duplicate-client-name` validation in `src/context.ts` for explicit `optionsBag.name` collisions.
5. Add unit tests covering decorator resolution, cascading, scope precedence, `exact(...)`, `@override`, LRO/paging, diagnostics, and `duplicate-client-name`, and update TCGC reference docs (`pnpm regen-docs` and `guideline.md`).

### Phase 2: Emitter Adoption

1. Update `typespec-go` (`src/tcgcadapter/clients.ts`) and `typespec-ts` (`src/modular/helpers/operation-helpers.ts`) to honor `method.optionsBag?.name` and `isExactName`.
2. Coordinate adoption in `typespec-rust`, `typespec-java`, and `typespec-csharp` for both `optionsBag.enabled` and `optionsBag.name`.

### Phase 3: Client Options Bag Renaming (Optional Follow-Up)

1. Honor `@clientName` / `isExactName` on `ClientInitializationOptions.parameters` and evaluate adding `optionsName?: string` on `ClientInitializationOptions`.
2. Update emitters to honor `client.clientInitialization.name` when `isGeneratedName === false`.
