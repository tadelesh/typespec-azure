# Options Bag Configuration and Naming

Tracks [Azure/typespec-azure#2370](https://github.com/Azure/typespec-azure/issues/2370): configuring operation options bag generation and unifying synthesized options bag naming metadata across operations and clients in TCGC.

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
- **`@override` with an unmarked `model` alone**: Forces authors to manually declare and maintain every parameter property inside a separate TypeSpec model, breaking automatic propagation when new optional parameters are added in later API versions, and cannot cascade across a `Namespace` or `Interface`. More importantly, without a marker, `@override` produces a regular `SdkModelType` parameter on `method.parameters`, not the emitter's native operation options bag: `typespec-go` evaporates an all-optional parameter group into its default `<Client><Method>Options` struct (discarding the custom model name), and `typespec-ts` nests the model inside `<Group><Op>OptionalParams` (double-wrapping it). Marking a model parameter with `@optionsBag` solves this recognition gap when authors intentionally compose options bag membership via `@override`.
- **`@clientOption` (experimental escape hatch)**: Always emits a warning requiring `#suppress`, exposes no typed contract on `SdkServiceMethod`, and bypasses TCGC cascading, scope resolution, and duplicate-name validation.

## Goals and Non-Goals

### Goals

- Let spec authors opt in to or opt out of operation options bag generation at the `Namespace`, `Interface`, or `Operation` level, scoped to specific language emitters via `DecoratorOptions`.
- Let spec authors override the synthesized options bag type name for a specific `Operation` (via `@optionsBag`) and for a client (via `@clientInitialization`), including `exact(...)` support to preserve exact casing.
- Let spec authors explicitly compose an operation's native options bag by marking a `Model`-typed operation parameter with `@optionsBag` (directly or inside an `@override` operation), so emitters treat that model as the operation's native options bag instead of a regular parameter group.
- Expose one unified `SdkOptionsBag` metadata interface in the TCGC type graph across both operations (`SdkServiceMethodBase.optionsBag`) and clients (`SdkClientInitializationType.optionsBag`), while keeping the TypeSpec decorators separate to avoid target ambiguity on `Namespace` and `Interface`.
- Preserve `SdkServiceMethod.parameters` and `SdkHttpOperation` wire parameter mappings unchanged so existing emitters do not break or double-wrap options bags.
- Reuse existing TCGC infrastructure (`DecoratorOptions`, `setScopedDecoratorData`, `getScopedDecoratorData`, `normalizeExactName`, `unsupported-scope`, and `duplicate-client-name`).

### Non-Goals

- Modeling emitter-specific runtime options inside TCGC (such as `OperationOptions`, `ClientMethodOptions`, `RequestContext`, `abortSignal`, or `updateIntervalInMs`). Emitters continue to own runtime fields.
- Standardizing one cross-language default naming pattern across emitters. When `name` is omitted (and no explicit parameter model is marked), each emitter keeps its own idiomatic naming convention (`...Options`, `...OptionalParams`, client prefixes, etc.).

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
   * Valid only when targeting an `Operation`. When targeting a `ModelProperty` parameter, use the
   * parameter's `Model` name (or `@clientName` on that model) instead.
   */
  name?: string;
}

extern dec optionsBag(
  target: Operation | Interface | Namespace | ModelProperty,
  options?: valueof OptionsBagConfig
);
```

`@optionsBag` supports two complementary modes depending on its target:

- **Automatic mode (`Namespace | Interface | Operation`)**: Controls whether emitters generate their standard automatic options bag (cascading `enabled` down the hierarchy) and optionally overrides the synthesized type name on an `Operation`. Best for namespace-wide opt-in, zero-optional-parameter renames, and automatic inclusion of future optional parameters.
- **Composed parameter mode (`ModelProperty`, directly or inside `@override`)**: Marks a `Model`-typed operation parameter as the operation's native options bag, mirroring how `@clientInitialization({ parameters: MyClientOptions })` composes client initialization options. Best for explicitly controlling parameter membership, parameter name, docs, or sharing an options model across operations.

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

// 7. Compose an operation's native options bag via @override by marking a model parameter.
model ListWidgetsCustomOptions {
  filter?: string;
  top?: int32;
}

op listWidgetsCustom(
  resourceGroupName: string,
  @optionsBag options?: ListWidgetsCustomOptions,
): void;

@@override(MyNamespace.listWidgets, listWidgetsCustom, "go");

// 8. Mark a model parameter directly in main.tsp without @override.
op searchWidgets(
  query: string,
  @optionsBag options?: SearchWidgetsOptions,
): Widget[];
```

## TCGC Type Graph Design

### Unified `SdkOptionsBag` Interface

Introduce one shared `SdkOptionsBag` interface in `packages/typespec-client-generator-core/src/interfaces.ts` and expose it as an optional `optionsBag` property on both `SdkServiceMethodBase<TServiceOperation>` and `SdkClientInitializationType`:

```ts
/**
 * Customization metadata for an emitter-synthesized options bag (operation-level or client-level).
 */
export interface SdkOptionsBag {
  /**
   * Whether the spec explicitly enabled (`true`) or disabled (`false`) options bag generation.
   * For client-level options bags (`SdkClientInitializationType.optionsBag`), this is always `true`.
   */
  enabled: boolean;

  /**
   * Explicit custom type name for the options bag.
   * Undefined when the emitter should use its own default naming strategy.
   */
  name?: string;

  /**
   * Whether `name` was set via `exact(...)` and must be preserved as-is without emitter casing
   * transformations.
   */
  isExactName: boolean;

  /**
   * Reference to the `SdkMethodParameter` marked with `@optionsBag` (directly or via `@override`).
   * Present only for operation methods using composed parameter mode; undefined for automatic
   * operation options bags and client options bags. When set, `name` and `isExactName` come from
   * this parameter's `SdkModelType` (honoring `@clientName` and `exact(...)`).
   */
  parameter?: SdkMethodParameter;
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
  optionsBag?: SdkOptionsBag;
}

export interface SdkClientInitializationType extends SdkTypeBase {
  kind: "clientinitialization";
  name: string;
  /** Whether name is created by TCGC. */
  isGeneratedName: boolean;
  /** Whether name should be used exactly as-is, without casing transformations. */
  isExactName: boolean;
  /**
   * Client options bag customization from `@clientInitialization` (`optionsName` or a named `parameters` model).
   * Undefined when no explicit client options bag name customization applies (emitters use their default naming).
   */
  optionsBag?: SdkOptionsBag;
  // ... existing properties ...
}
```

Placing `optionsBag` on `SdkServiceMethodBase` covers all four method kinds (`SdkBasicServiceMethod`, `SdkPagingServiceMethod`, `SdkLroServiceMethod`, and `SdkLroPagingServiceMethod`). Exposing the same `SdkOptionsBag` shape on `SdkClientInitializationType` lets emitters consume client-level and operation-level options bag naming overrides through one consistent helper while preserving existing `SdkClientInitializationType.name`, `isGeneratedName`, and `isExactName` fields for backward compatibility.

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

When `@optionsBag` marks a model parameter via `@override` (`@optionsBag options?: ListWidgetsCustomOptions`):

```yaml
methods:
  - kind: basic
    name: listWidgets
    parameters:
      - kind: method
        name: resourceGroupName
      - &p1
        kind: method
        name: options
        optional: true
        type:
          kind: model
          name: ListWidgetsCustomOptions
          properties:
            - name: filter
            - name: top
    optionsBag:
      enabled: true
      name: ListWidgetsCustomOptions
      isExactName: false
      parameter: *p1
```

When `@@clientInitialization(MyService, { optionsName: "CustomServiceOptions", scope: "go" })` customizes the client options bag name:

```yaml
clients:
  - kind: client
    name: MyServiceClient
    clientInitialization:
      kind: clientinitialization
      name: CustomServiceOptions
      isGeneratedName: false
      isExactName: false
      optionsBag:
        enabled: true
        name: CustomServiceOptions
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

### Composed Parameter Mode (`@optionsBag` on `ModelProperty`)

When an operation parameter (either on the original operation or on the active `@override` operation) is decorated with `@optionsBag` for the current emitter scope:

1. **Resolution**: `getSdkBasicServiceMethod` detects the marked `SdkMethodParameter` during method parameter construction and sets `method.optionsBag` to `{ enabled: true, name: modelType.name, isExactName: modelType.isExactName, parameter: sdkMethodParam }`. Because `modelType` is created through TCGC's standard type pipeline, `@clientName` and `exact(...)` on the parameter's `Model` are honored automatically.
2. **Keeping `methodParameterSegments` intact**: The marked `SdkMethodParameter` remains in `method.parameters`, so `operation.*.methodParameterSegments` paths (such as `[options, filter]`) continue to work unchanged. Emitters identify the composed bag by checking `param === method.optionsBag?.parameter` and merge their runtime options (`OperationOptions`, `ClientMethodOptions`, LRO fields) into that model instead of evaporating it (Go) or double-wrapping it (TypeScript).
3. **Excluding options-bag-only models from `SdkPackage.models`**: Models referenced **only** via an `@optionsBag` parameter are excluded from `SdkPackage.models` (matching `SdkClientInitializationType` and `serviceConfigurations.audience`), preventing emitters from generating a duplicate wire model and JSON/XML serializer. If the same model is also used as a wire request or response payload elsewhere, it remains in `SdkPackage.models` (and TCGC emits a warning recommending a dedicated options model).
4. **Precedence with operation/container `@optionsBag`**: If an operation has a marked `@optionsBag` parameter and also inherits or declares `@optionsBag` on the `Operation`, `Interface`, or `Namespace`:
   - If the operation itself explicitly sets `enabled: false` for the same scope, TCGC emits an `invalid-options-bag` conflict warning and honors `enabled: false` (omitting `parameter`).
   - If the operation itself explicitly sets `name` for the same scope alongside a marked `@optionsBag` parameter, TCGC emits an `invalid-options-bag` conflict warning and prefers the marked parameter's model name (authors should rename the model with `@clientName` instead).
   - Otherwise, the marked parameter takes precedence over container-level cascading defaults.
5. **Ungrouped optional parameters**: If an operation has optional parameters outside the marked `@optionsBag` parameter, languages that allow positional optional parameters (Java, C#) keep them positional, while always-options-bag languages (Go, TypeScript, Rust) merge remaining ungrouped optional parameters into the composed options bag (see Open Questions on whether TCGC should warn).
6. **Sharing a composed options model across operations**: Multiple operations may mark a parameter referencing the same `Model` (for example, `SharedListOptions`). Emitters reuse the shared options type when compatible, and TCGC emits a warning if the same options model is shared across operations with incompatible runtime bags (such as an LRO operation and a non-LRO operation) or conflicting ungrouped optional parameters.

### Interaction with Other TCGC Decorators

- **`@clientLocation` and `@client`**: Resolution follows the operation's declaration hierarchy (consistent with `@convenientAPI` and `@overrideApiVersion`). For explicit client namespaces defining `op foo is MyService.foo`, placing `@@optionsBag(MyClient, #{ scope: "java" })` on the client namespace or interface applies to `foo` because `foo` is declared inside `MyClient`.
- **`@override` and parameter transformation functions (`replaceParameter`, `removeParameter`, `addParameter`, `reorderParameters`)**:
  - For **automatic mode** (`@optionsBag` on `Namespace | Interface | Operation`), `@optionsBag` is read from the target service operation while `method.parameters` reflects the overridden signature.
  - For **composed parameter mode** (`@optionsBag` on `ModelProperty`), TCGC checks the effective operation's parameters (the `@override` operation when present, otherwise the service operation). An unmarked `Model` parameter introduced by `@override` remains a regular parameter group (not `method.optionsBag.parameter`), preserving backward compatibility.
- **`@access("internal")`**: When `isExactName` is `false`, emitters that encode visibility in casing (such as Go's unexported `camelCase` structs for internal methods) apply their visibility casing rules to `optionsBag.name`. When `isExactName` is `true` (via `exact(...)`), emitters preserve `optionsBag.name` verbatim.
- **LRO and Paging operations**: Because `optionsBag` lives on `SdkServiceMethodBase`, it applies uniformly to basic, paging, LRO, and LRO-paging methods. For paging operations with a separate `nextLinkOperation`, `@optionsBag` on the primary operation applies to that primary method's options bag.
- **`exact(...)`**: `options.name` is normalized with `normalizeExactName()`, setting `isExactName: true` when wrapped in `exact(...)` and `false` otherwise.

## Validation and Diagnostics

| Diagnostic | Severity | Trigger Condition | Runtime Behavior |
| --- | --- | --- | --- |
| `invalid-options-bag` (`nameOnNonOperation`) | `warning` (or `error`, see Open Questions) | `name` is specified when `@optionsBag` targets a `Namespace`, `Interface`, or `ModelProperty` | Ignore `name`; still apply remaining settings |
| `invalid-options-bag` (`nameWhenDisabled`) | `warning` | Both `enabled: false` and `name` are specified in the same `@optionsBag` call | Ignore `name`; apply `enabled: false` |
| `invalid-options-bag` (`disabledOnParameter`) | `warning` | `enabled: false` is specified when `@optionsBag` targets a `ModelProperty` | Ignore `@optionsBag` on the parameter |
| `invalid-options-bag` (`invalidParameterTarget`) | `error` | `@optionsBag` targets a `ModelProperty` that is not an operation parameter, is not typed as a `Model`, is a direct `@body` payload, or is elevated to `onClient` | Ignore `@optionsBag` on the parameter |
| `invalid-options-bag` (`multipleParameters`) | `error` | More than one parameter on the same operation is marked with `@optionsBag` in the active scope | Use the first marked parameter; ignore extras |
| `invalid-options-bag` (`parameterConflict`) | `warning` | An operation has both a marked `@optionsBag` parameter and a conflicting operation-level `@optionsBag` (`name` or `enabled: false`) in the same scope | Follow conflict precedence rules above |
| `invalid-options-bag` (`wireModelUsedAsOptionsBag`) | `warning` | A `Model` marked via `@optionsBag` on a parameter is also used as a wire request/response body model | Keep model in `SdkPackage.models` |
| `invalid-options-bag` (`emptyName`) | `warning` | `name` in `@optionsBag` or `optionsName` in `@clientInitialization` is empty (`""`) or whitespace-only (including `exact("")`) | Ignore the empty name; still apply remaining settings |
| `duplicate-client-name` (existing) | `error` | An explicit `optionsBag.name` (operation-level or client-level) collides with another type (`SdkModelType`, `SdkEnumType`, `SdkUnionType`, `SdkClientType`) or another explicit `optionsBag.name` in the same namespace (excluding intentional reuse of the same `Model` across operations via parameter mode) | Reported by extending TCGC's existing duplicate-name validation |
| `unsupported-scope` (existing linter rule) | `warning` | `options.scope` contains an unsupported language identifier | Handled automatically because the decorator parameter is named `options` and carries `scope` |

## Emitter Adoption Guide

When an emitter generates an operation options bag in automatic mode (`optionsBag.parameter === undefined`), the parameters placed in the bag remain emitter-determined following Azure SDK guidelines: optional method parameters (`param.optional && !param.onClient`) plus language-native runtime/pipeline options, while required method parameters remain positional.

When an emitter receives a composed options bag (`optionsBag.parameter !== undefined`), it skips emitting `optionsBag.parameter` as a regular parameter/parameter-group and instead generates the method's native options bag from `optionsBag.parameter.type` (using `optionsBag.name` / `optionsBag.isExactName`, the parameter's name/docs, its model properties, and the emitter's native runtime options).

| Emitter | When `method.optionsBag` is `undefined` | When `enabled === true` and `name` is unset | When `enabled === true` and `name` is set (automatic or `parameter`) | When `enabled === false` |
| --- | --- | --- | --- | --- |
| Go (`typespec-go`) | Existing default (`<Prefix><Method>Options` in `tcgcadapter/clients.ts`) | Same as default | Use `optionsBag.name` (applying `ensureNameCase(name, sdkMethod.access === "internal")` unless `isExactName` is `true`); when `optionsBag.parameter` is set, populate `method.optionalParamsGroup` from that model instead of evaporating it | No-op (Go Azure SDK guidelines always require an options struct parameter on every client method) |
| TypeScript (`typespec-ts`) | Existing default (`<Prefix><Operation>OptionalParams` in `modular/helpers/operation-helpers.ts`) | Same as default | Use `optionsBag.name` (applying `normalizeName(name, NameType.Interface)` unless `isExactName` is `true`); when `optionsBag.parameter` is set, emit it directly as the interface extending `OperationOptions` instead of nesting it | No-op (TS modular always generates an `OptionalParams` interface extending `OperationOptions`) |
| Rust (`typespec-rust`) | Existing default | Generate options struct using Rust's default `<Client><Method>Options` naming | Use `optionsBag.name` (applying Rust type casing unless `isExactName` is `true`); when `optionsBag.parameter` is set, build the options struct from its properties + `ClientMethodOptions` | Omit options struct if Rust supports opt-out; otherwise no-op |
| Java (`typespec-java`) | Existing default (flat parameters / overloads) | Generate options bag class for optional parameters using Java's default naming (`<Method>Options`) | Generate options bag class named `optionsBag.name` (applying PascalCase unless `isExactName` is `true`); when `optionsBag.parameter` is set, expose that model's properties as the options class | Generate flat parameters (overrides enclosing namespace/interface `@optionsBag`) |
| C# (`typespec-csharp`) | Existing default (positional optional parameters) | Generate convenience options bag (where supported) using C#'s default naming | Generate convenience options bag named `optionsBag.name` (applying PascalCase unless `isExactName` is `true`); when `optionsBag.parameter` is set, expose that model's properties as the options class | Generate flat parameters (overrides enclosing namespace/interface `@optionsBag`) |
| Python (`typespec-python`) | Existing default (keyword-only args) | Ignored (Python uses native keyword arguments) | Ignored (for `optionsBag.parameter`, unwrap model properties to keyword arguments) | Ignored |

## Client-Level Options Bags (`@clientInitialization` and `SdkClientInitializationType.optionsBag`)

Client initialization options bags (such as `MyServiceClientOptions` or `MyServiceClientOptionalParams`) remain configured through `@clientInitialization` rather than `@optionsBag`, because a `Namespace` or `Interface` plays a dual role as both a client and a container of operations. Keeping the decorators separate avoids target ambiguity while unifying the TCGC type graph output via `SdkOptionsBag`.

### Proposed TypeSpec API Extension

Extend `ClientInitializationOptions` in `lib/decorators.tsp` with an optional `optionsName` property:

```typespec
model ClientInitializationOptions extends DecoratorOptions {
  parameters?: Model;
  initializedBy?: EnumMember | Union;

  /**
   * Explicit type name for the client's synthesized options bag (for example `"CustomServiceOptions"`).
   * Supports `exact("...")` to prevent emitter casing transformations.
   * Takes precedence over the `parameters` model name when both are specified.
   */
  optionsName?: string;
}
```

Using `optionsName` (rather than `name`) avoids ambiguity in `isClientInitializationOptionsBag` (`src/internal-utils.ts`) for legacy raw parameter models that happen to define an ordinary client parameter named `name: string`. `isClientInitializationOptionsBag` is updated to treat `optionsName` as an options-bag property alongside `parameters` and `initializedBy`.

### Authoring Examples

```typespec
// 1. Rename a client's options bag without defining a custom parameters model.
@@clientInitialization(MyService, {
  optionsName: "CustomServiceOptions",
  scope: "go",
});

// 2. Rename a client's options bag with exact casing preserved.
@@clientInitialization(MyService, {
  optionsName: exact("MyService_ClientOptions"),
});

// 3. Rename a client's options bag via @clientName on a custom parameters model.
@clientName("CustomServiceOptions", "go")
model MyInitParams {
  blobName: string;
}

@@clientInitialization(MyService, {
  parameters: MyInitParams,
});
```

### Resolution Precedence and Backward Compatibility

In `createSdkClientInitializationType` (`src/clients.ts`), TCGC resolves the client options bag name in the following order:

1. `initializationOptions.optionsName` (normalized via `normalizeExactName`, ignoring empty or whitespace-only values with a warning).
2. `initializationOptions.parameters`, using `getLibraryName(context, initializationOptions.parameters)` and `isExactClientName(context, initializationOptions.parameters)` when the model is named (fixing the current gap where `@clientName` and `exact(...)` on `parameters` are ignored).
3. Default generated name `${client.name}Options`.

When rule 1 or rule 2 supplies an explicit name:

- `clientInitialization.name` is set to that name, `isGeneratedName` is `false`, and `isExactName` reflects `exact(...)`.
- `clientInitialization.optionsBag` is set to `{ enabled: true, name, isExactName }`.
- The explicit name participates in TCGC's `duplicate-client-name` validation alongside operation `optionsBag.name`.

When rule 3 applies (no explicit customization):

- `clientInitialization.name` remains `${client.name}Options`, `isGeneratedName` is `true`, `isExactName` is `false`.
- `clientInitialization.optionsBag` is `undefined`, preserving existing `tcgc-output.yaml` snapshots and telling emitters to keep their default client options naming.

### Emitter Adoption for Client Options Bags

Emitters read `client.clientInitialization.optionsBag` with the same helper they use for `method.optionsBag`:

- When `client.clientInitialization.optionsBag?.name` is set, use it (applying language casing unless `isExactName` is `true`).
- When `client.clientInitialization.optionsBag` is `undefined`, keep the emitter's existing default (for example, `go.newClientOptions` in `typespec-go` or `${getClassicalClientName(client)}OptionalParams` in `typespec-ts`).

## Alternatives Considered

### Consolidating Client-Level and Operation-Level Options Bags

- **Unify the TCGC metadata type (`SdkOptionsBag`), keep decorators separate (`@optionsBag` + `@clientInitialization`) (Recommended)**: A `Namespace` or `Interface` represents both a client (owning a client options bag) and an operation container (cascading operation settings). Keeping `@optionsBag` for operations and `@clientInitialization` for clients eliminates target ambiguity and avoids non-client namespace edge cases, while sharing `SdkOptionsBag` gives emitters one uniform type-graph contract.
- **Single `@optionsBag` decorator with a `kind?: "operation" | "client"` discriminator**: Removes ambiguity (`@@optionsBag(MyService, #{ kind: "client", name: "MyServiceOptions" })`), but mixes unrelated lifecycles and requires extra cross-field validation (`kind: "client"` is invalid on `Operation`, non-client grouping namespaces, and with `enabled: false`).
- **Infer intent from properties on `Namespace` / `Interface` (`name` = client, `enabled` = operations)**: Avoids a discriminator, but creates subtle traps: setting `name` on a client namespace cannot safely default `enabled` to `true` for child operations, and applying `name` to a non-client grouping namespace fails unexpectedly.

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
2. **Severity of `name` on `Namespace` / `Interface` / `ModelProperty`**: Should passing `name` on a non-`Operation` target emit an `error` or a `warning`? A `warning` that ignores `name` matches TCGC's pattern for `empty-client-name` and `client-location-conflict`, while an `error` prevents silent misconfiguration earlier.
3. **`enabled: false` on always-options-bag emitters (Go, TypeScript)**: Should Go and TypeScript silently treat `enabled: false` as a no-op, or should TCGC/emitters report a warning when a spec explicitly sets `enabled: false` for a language whose SDK guidelines forbid omitting operation options?
4. **Ungrouped optional parameters with a marked `@optionsBag` parameter**: When a `ModelProperty` is marked with `@optionsBag` and additional optional parameters exist outside that model, should TCGC emit a warning for always-options-bag languages (Go, TypeScript, Rust), or silently allow emitters to merge them into the marked bag?

## Implementation Plan

### Phase 1: TCGC Core

1. Declare `OptionsBagConfig`, `extern dec optionsBag` (targeting `Operation | Interface | Namespace | ModelProperty`), and `ClientInitializationOptions.optionsName?: string` in `lib/decorators.tsp`, and regenerate extern signatures (`pnpm gen-extern-signature`).
2. Implement `$optionsBag`, `getMethodOptionsBag`, and parameter-level `@optionsBag` lookup in `src/decorators.ts` using `setScopedDecoratorData` / `getScopedDecoratorData` and `normalizeExactName`, and update `isClientInitializationOptionsBag` in `src/internal-utils.ts` for `optionsName`.
3. Add the shared `SdkOptionsBag` interface (including `parameter?: SdkMethodParameter`) in `src/interfaces.ts` and expose `optionsBag?: SdkOptionsBag` on both `SdkServiceMethodBase` and `SdkClientInitializationType`.
4. Populate `method.optionsBag` in `getSdkBasicServiceMethod` (`src/methods.ts`), exclude options-bag-only models from `SdkPackage.models` in `src/types.ts` / `src/package.ts`, and populate `clientInitialization.optionsBag` (while honoring `optionsName`, `@clientName`, and `isExactName` on `parameters`) in `createSdkClientInitializationType` (`src/clients.ts`).
5. Add `invalid-options-bag` diagnostics (with diagnostic docs under `src/diagnostics/`) and extend `duplicate-client-name` validation in `src/context.ts` for explicit operation-level and client-level `optionsBag.name` collisions.
6. Add unit tests covering automatic mode, composed parameter mode (direct and via `@override`), model exclusion from `SdkPackage.models`, cascading, scope precedence, `exact(...)`, LRO/paging, `@clientInitialization` `optionsName` / `@clientName`, diagnostics, and `duplicate-client-name`, and update TCGC reference docs (`pnpm regen-docs` and `guideline.md`).

### Phase 2: Emitter Adoption

1. Update `typespec-go` (`src/tcgcadapter/clients.ts`) and `typespec-ts` (`src/modular/helpers/operation-helpers.ts`, `src/modular/build-operations.ts`, `src/modular/build-client-context.ts`, `src/modular/build-classical-client.ts`) to consume `optionsBag?.name`, `optionsBag?.isExactName`, and `optionsBag?.parameter` uniformly for both methods and clients.
2. Coordinate adoption in `typespec-rust`, `typespec-java`, and `typespec-csharp` for operation `optionsBag` (automatic and composed parameter modes) and client `clientInitialization.optionsBag`.
