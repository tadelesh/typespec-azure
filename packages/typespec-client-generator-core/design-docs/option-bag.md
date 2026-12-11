# Operation options bag configuration and naming

Tracks [Azure/typespec-azure#2370](https://github.com/Azure/typespec-azure/issues/2370): configuring operation options bag generation, renaming synthesized options bag types, and marking explicit `@override` options bag parameters in `@azure-tools/typespec-client-generator-core` (TCGC).

## Overview

This design covers operation-level options bags across three scenarios:

1. **Renaming an emitter-synthesized options bag**: Customize the type name of an operation's generated options bag without renaming the operation itself.
2. **Toggling options bag generation**: Enable or disable options bag generation at the `Namespace`, `Interface`, or `Operation` level for spread-by-default languages while preserving each emitter's default behavior when unset.
3. **Marking an explicit `@override` options bag parameter**: Decorate a model-typed parameter on an `@override` operation so emitters treat it as the method's options bag instead of a regular parameter group or nested property.

Client-level initialization options (`SdkClientInitializationType`) remain governed by `@clientInitialization`.

## TypeSpec decorator

Add `OptionBagOptions` and `@optionBag` in `Azure.ClientGenerator.Core` (`packages/typespec-client-generator-core/lib/decorators.tsp`):

```typespec
namespace Azure.ClientGenerator.Core;

/**
 * Configuration options for operation options bag generation and naming.
 *
 * Inherits `scope` from `DecoratorOptions`, so `options.scope` can select which language emitters the `@optionBag` customization applies to.
 */
model OptionBagOptions extends DecoratorOptions {
  /**
   * Whether to generate an options bag for the target operation(s).
   * Valid only when targeting `Operation`, `Interface`, or `Namespace`.
   * - `true`: enable options bag generation.
   * - `false`: disable options bag generation, overriding any inherited namespace or interface setting.
   * - omitted: preserve the inherited namespace/interface setting or the emitter's language default.
   */
  enabled?: boolean;

  /**
   * Explicit type name for the synthesized options bag.
   * Valid only when targeting an `Operation`. Supports `exact("...")` to prevent emitter casing transformations.
   */
  name?: string;
}

/**
 * Configures options bag generation and naming for client methods, or marks an `@override` operation parameter as the method's explicit options bag.
 *
 * - On a `Namespace` or `Interface`: `options.enabled` propagates to all operations within that scope unless overridden on a closer interface or operation.
 * - On an `Operation`: configures `options.enabled` and/or `options.name` for the operation's synthesized options bag.
 * - On a `ModelProperty` (an `@override` operation parameter): designates that model-typed parameter as the method's explicit options bag. The options bag type name comes from the parameter's model (respecting `@clientName` and `exact()` on that model).
 *
 * @param target The target operation, interface, namespace, or `@override` operation parameter.
 * @param options Optional configuration for implicit options bags (`enabled`, `name`) and language `scope`. May be omitted when decorating an `@override` parameter.
 * @param scope Optional positional language scope string (alternative to `options.scope`). If both `options.scope` and `scope` are set with conflicting values, TCGC reports `conflicting-scope` and uses `options.scope`.
 */
extern dec optionBag(
  target: Operation | Interface | Namespace | ModelProperty,
  options?: valueof OptionBagOptions,
  scope?: valueof string
);
```

### Usage examples

#### Implicit (synthesized) options bag

```typespec title="client.tsp"
import "./main.tsp";
import "@azure-tools/typespec-client-generator-core";

using Azure.ClientGenerator.Core;

// Enable options bag generation for Java across a namespace using Java's default naming strategy.
@@optionBag(MyNamespace, #{ enabled: true }, "java");

// Opt out a single operation inside that namespace.
@@optionBag(MyNamespace.ping, #{ enabled: false }, "java");

// Enable options bag generation for a single operation in Rust using Rust's default naming strategy.
@@optionBag(MyNamespace.myOperation, #{ enabled: true }, "rust");

// Rename the synthesized options bag for a single operation in Go.
@@optionBag(MyNamespace.myOperation, #{ name: "MyOperationOptions" }, "go");

// Rename across all languages that emit an options bag, without altering spread defaults in other languages.
@@optionBag(MyNamespace.myOperation, #{ name: "CustomOperationOptions" });

// Enable and explicitly name an options bag for Java in a single call.
@@optionBag(MyNamespace.myOperation, #{ enabled: true, name: "MyOperationOptions", scope: "java" });

// Preserve exact casing on the options bag name.
@@optionBag(MyNamespace.myOperation, #{ name: exact("HTTPGetOptions") }, "go");
```

#### Explicit options bag parameter in `@override`

```typespec title="main.tsp"
@service
namespace MyService;

op listItems(
  @path container: string,
  @query top?: int32,
  @query filter?: string,
  @header ifMatch?: string,
): Item[];
```

```typespec title="client.tsp"
import "./main.tsp";
import "@azure-tools/typespec-client-generator-core";

using Azure.ClientGenerator.Core;

namespace MyCustomizations;

// Optional language-specific rename uses standard @clientName on the options model itself.
@clientName("ContainerListItemsOptions", "go")
model ListItemsOptions {
  top?: int32;
  filter?: string;
  ifMatch?: string;
}

// Mark the override parameter as the explicit options bag.
op listItemsOverride(
  @path container: string,
  @optionBag options?: ListItemsOptions,
): void;

@@override(MyService.listItems, listItemsOverride);

// Alternatively, scope @optionBag directly on the override parameter when @@override is shared across languages:
// op listItemsOverride(@path container: string, @optionBag(#{ scope: "java, csharp" }) options?: ListItemsOptions): void;
```

Multiple `@override` operations can also share the same options bag model (`model CommonListOptions { ... }`), in which case each method's `optionBag.parameter.type` points to the same `SdkModelType` instance.

## Resolution semantics and precedence

### Independent scoped storage

Store decorator state under three separate state symbols via `setScopedDecoratorData`, matching `@clientServiceAudience`:

- `optionBagEnabledKey`: stores `boolean` on `Operation | Interface | Namespace`.
- `optionBagNameKey`: stores raw `string` (preserving any `exact()` marker) on `Operation`.
- `optionBagParameterKey`: stores `true` on an `@override` parameter (`ModelProperty`).

Storing fields separately ensures that setting `enabled` in one declaration or scope does not overwrite `name` from another declaration or scope. Scope resolution reconciles `options?.scope` against the trailing positional `scope` argument using the same rules as `resolveScopeFromOptions` (reporting `conflicting-scope` if they disagree and preferring `options.scope`), then applies standard TCGC scope precedence: explicit positive scope > negation scope > unscoped, with later declarations of the same specificity winning.

### Explicit `@optionBag` override parameter precedence

When an operation has an active `@override` for the current emitter scope, TCGC checks whether any in-scope parameter on that override operation is marked with `optionBagParameterKey`:

1. **Explicit parameter takes precedence**: If an active `@optionBag` override parameter is present, it defines the method's options bag (`enabled: true`, `parameter: <SdkMethodParameter>`). Its `name` and `isExactName` are resolved from the parameter's `SdkModelType` (honoring `@clientName` and `exact()` on that model). It overrides any inherited `Interface` or `Namespace` `@optionBag` setting.
2. **Conflict with operation-level `@optionBag`**: If the original `Operation` itself also declares `optionBagEnabledKey` or `optionBagNameKey` for the same active emitter scope while an explicit `@optionBag` override parameter is active, TCGC reports an `invalid-option-bag` (`conflictWithOverrideParameter`) warning and honors the explicit `@optionBag` override parameter.
3. **Parameter optionality**: `optionBag.parameter.optional` preserves whether the override parameter was declared optional (`options?: ListItemsOptions`) or required (`options: UploadOptions`, for example when the options bag includes required properties).
4. **Remaining flat parameters**: If an `@override` leaves some optional parameters outside the `@optionBag` model (for example `op listOverride(@path id: string, top?: int32, @optionBag options?: ListOptions): void`), `method.parameters` retains all three parameters in order (`id`, `top`, `options`), while `optionBag.parameter` identifies `options` as the options bag.
5. **Models list and linter compatibility**: The explicit options bag `Model` remains referenced via `optionBag.parameter.type` and stays in `SdkPackage.models` (with `UsageFlags.Input`, and without `UsageFlags.Json`/`UsageFlags.Xml` unless also used as a wire body), preserving backwards compatibility with existing `@override` handling and supporting shared options bag models across operations. Update the `csharp-model-suffix` linter rule (`packages/typespec-client-generator-core/src/rules/csharp-model-suffix.ts`) to skip models used as an `@optionBag` parameter so `*Options` names do not trigger false warnings.

### Hierarchy precedence for implicit `enabled`

When no explicit `@optionBag` override parameter is active for the current emitter scope, resolution of `enabled` mirrors `getConvenientOrProtocolValue` in `packages/typespec-client-generator-core/src/decorators.ts`:

1. Check `optionBagEnabledKey` on the `Operation` itself.
2. If undefined and `operation.interface` exists, check `operation.interface`.
3. If still undefined, walk `operation.namespace` up to the root namespace (innermost namespace wins).
4. If no declaration applies for the active emitter scope, `enabled` resolves to `undefined` (use the emitter's default behavior).

Hierarchy resolution follows the operation's **declaration** interface and namespace chain (consistent with `@convenientAPI`, `@protocolAPI`, and `@overrideApiVersion`), not a destination client assigned via `@clientLocation` or a separate `@client` wrapper.

### Operation-only resolution for implicit `name`

For implicit options bags, `name` is resolved only on the `Operation` itself (`getScopedDecoratorData(context, optionBagNameKey, operation)`). It does not inherit from enclosing `Interface` or `Namespace` declarations because sharing a single static type name across multiple operations causes type name collisions.

### Interactions with other TCGC features

- **`exact()`**: Implicit `name` values are normalized with `normalizeExactName(rawName)` (consistent with `@clientName`, `@clientLocation`, and `@clientServiceAudience`), stripping the internal marker and setting `isExactName: true`. Explicit `@optionBag` override parameters inherit `isExactName` directly from their `SdkModelType` (via `@clientName(exact("..."))` on the model).
- **`@override`**: For implicit options bags, `@optionBag` must be applied to the original service `Operation`, not to the override helper operation itself. For explicit options bags, `@optionBag` is applied to the model-typed parameter (`ModelProperty`) of the override helper operation. If an `@override` is used without an `@optionBag` parameter, operation-level `@optionBag` still composes cleanly with `@override` (`@override` shapes `SdkServiceMethod.parameters`, while `@optionBag` populates `SdkServiceMethodBase.optionBag`).
- **Operation templates (`op foo is Template<...>`)**: TypeSpec copies decorators onto instantiated operations, and `@@optionBag(MyNamespace.foo, ...)` augments the concrete operation directly.
- **`@access(Access.internal)`**: `optionBag` does not change method accessibility. Emitters that encode visibility via identifier casing (such as Go unexported names when `method.access === "internal"`) apply their visibility casing to `optionBag.name` unless `optionBag.isExactName` is `true`.

## TCGC type graph representation

Add `SdkOptionBag` and an optional `optionBag` property to `SdkServiceMethodBase` in `packages/typespec-client-generator-core/src/interfaces.ts` (inherited by `SdkBasicServiceMethod`, `SdkPagingServiceMethod`, `SdkLroServiceMethod`, and `SdkLroPagingServiceMethod`):

```ts
export interface SdkOptionBag {
  /**
   * Explicit options bag generation toggle.
   * - `true`: generate an options bag (either via `@optionBag(#{ enabled: true })` or via an `@optionBag`-decorated `@override` parameter).
   * - `false`: do not generate an options bag.
   * - `undefined`: not explicitly specified; emitter uses its language default.
   */
  enabled?: boolean;

  /**
   * Explicit type name for the options bag, if specified.
   * - For an explicit `@optionBag` override parameter: mirrors `(parameter.type as SdkModelType).name`.
   * - For an implicit options bag on an `Operation`: resolved from `options.name`.
   * - `undefined` when the emitter should use its default options bag naming strategy.
   */
  name?: string;

  /**
   * Whether `name` was wrapped with `exact()` and must be used as-is without casing transformations.
   */
  isExactName: boolean;

  /**
   * The explicit method parameter representing the options bag when an `@override` parameter is decorated with `@optionBag`.
   * References the exact `SdkMethodParameter` entry in `SdkServiceMethodBase.parameters` (whose `type` is an `SdkModelType`).
   * Undefined for implicit/synthesized options bags configured on `Operation`, `Interface`, or `Namespace`.
   */
  parameter?: SdkMethodParameter;
}
```

On `SdkServiceMethodBase`:

```ts
interface SdkServiceMethodBase<
  TServiceOperation extends SdkServiceOperation,
> extends DecoratedType {
  // ...existing properties...

  /**
   * Options bag generation and naming metadata resolved from `@optionBag`.
   * Undefined when no `@optionBag` customization applies to this method for the current emitter.
   */
  optionBag?: SdkOptionBag;
}
```

### Resolution in `getSdkBasicServiceMethod`

Resolve `optionBag` once inside `getSdkBasicServiceMethod` (`packages/typespec-client-generator-core/src/methods.ts`) without adding a separate traversal pass:

- If `override` is present, check `methodParameters` (whose `__raw` originates from `override.parameters`) for any parameter decorated with `optionBagParameterKey` in the current scope:
  - Validate that at most one parameter is marked and its `type.kind === "model"` (not a `@body` parameter).
  - If valid, construct `optionBag: { enabled: true, name: modelType.name, isExactName: modelType.isExactName, parameter }`.
  - If `operation` also has direct `optionBagEnabledKey` or `optionBagNameKey` in the active scope, report `invalid-option-bag` (`conflictWithOverrideParameter`).
- Otherwise (no explicit `@optionBag` override parameter):
  - Resolve `enabled` via hierarchy lookup (`Operation` > `Interface` > `Namespace` chain).
  - Resolve `rawName` on `operation` and normalize with `normalizeExactName`.
  - If `enabled === undefined` and no valid `name` override exists, omit `optionBag` (`undefined`).
  - If `enabled === false` and a `name` override also exists on the same operation for the active scope, report `invalid-option-bag` (`nameWhenDisabled`) and omit `name` so emitters see `{ enabled: false, isExactName: false }`.
- Because `SdkPagingServiceMethod`, `SdkLroServiceMethod`, and `SdkLroPagingServiceMethod` all build on `getSdkBasicServiceMethod`, all four method kinds automatically inherit `optionBag`.

### Example TCGC type graph output

1. **No `@optionBag` applied**: `optionBag` is omitted (`undefined`), keeping existing `tcgc-output.yaml` snapshots unchanged.
2. **Namespace-enabled for Java** (`@@optionBag(MyNamespace, #{ enabled: true }, "java")`):

```yaml
methods:
  - kind: basic
    name: myOperation
    optionBag:
      enabled: true
      isExactName: false
```

3. **Explicit rename for Go** (`@@optionBag(MyNamespace.myOperation, #{ name: "MyOperationOptions" }, "go")`):

```yaml
methods:
  - kind: basic
    name: myOperation
    optionBag:
      name: MyOperationOptions
      isExactName: false
```

4. **Enabled with exact name** (`@@optionBag(MyNamespace.myOperation, #{ enabled: true, name: exact("HTTPGetOptions") }, "java")`):

```yaml
methods:
  - kind: basic
    name: myOperation
    optionBag:
      enabled: true
      name: HTTPGetOptions
      isExactName: true
```

5. **Explicit `@optionBag` parameter in `@override`** (`op listItemsOverride(@path container: string, @optionBag options?: ListItemsOptions): void`):

```yaml
methods:
  - kind: basic
    name: listItems
    isOverride: true
    parameters:
      - kind: method
        name: container
        optional: false
      - &optionsParam
        kind: method
        name: options
        optional: true
        type: *ListItemsOptions
    optionBag:
      enabled: true
      name: ListItemsOptions
      isExactName: false
      parameter: *optionsParam
    operation:
      kind: http
      parameters:
        - kind: query
          name: top
          methodParameterSegments:
            - - *optionsParam
              - *ListItemsOptions_top
        - kind: query
          name: filter
          methodParameterSegments:
            - - *optionsParam
              - *ListItemsOptions_filter
```

## Diagnostics and validation

Reuse existing TCGC diagnostics and rules wherever possible, and add a single focused diagnostic for invalid `@optionBag` usage:

| Condition | Diagnostic code | Severity | Behavior |
| --- | --- | --- | --- |
| `options.name` is empty or whitespace-only | `invalid-option-bag` (`emptyName`) | `warning` | Ignore `name`; retain `enabled` if specified. |
| `options.name` is specified on a `Namespace` or `Interface` | `invalid-option-bag` (`nameOnNonOperation`) | `warning` | Ignore `name`; retain `enabled` if specified. |
| Neither `enabled` nor `name` is specified in `options` on `Operation`, `Interface`, or `Namespace` | `invalid-option-bag` (`emptyOptions`) | `warning` | Ignore the decorator call. |
| `options.enabled` or `options.name` is specified on a `ModelProperty` target | `invalid-option-bag` (`unsupportedOptionOnParameter`) | `warning` | Ignore `enabled`/`name` (use `@clientName` on the parameter's model to rename it); keep the parameter marked as an options bag for `scope`. |
| `@optionBag` is applied to a `ModelProperty` that is not a parameter of an `@override` operation | `invalid-option-bag` (`notOverrideParameter`) | `warning` | Ignore the decorator call. |
| `@optionBag` is applied to an `@override` parameter whose type is not a `Model`, or that is decorated with `@body` | `invalid-option-bag` (`nonModelParameter`) | `warning` | Ignore `@optionBag` on that parameter; treat it as a normal override parameter. |
| More than one parameter on the same `@override` operation is decorated with `@optionBag` in the same scope | `invalid-option-bag` (`multipleOptionBagParameters`) | `error` | Report error; an operation can have at most one explicit options bag parameter per scope. |
| Resolved `enabled` is `false` while `name` is also specified on the operation for the same scope | `invalid-option-bag` (`nameWhenDisabled`) | `warning` | Emit `optionBag: { enabled: false, isExactName: false }` and ignore `name`. |
| Operation-level `@optionBag` (`enabled` or `name`) is declared on an operation whose active `@override` also has an `@optionBag` parameter in the same scope | `invalid-option-bag` (`conflictWithOverrideParameter`) | `warning` | Honor the explicit `@optionBag` override parameter and ignore the operation-level `@optionBag` setting. |
| `@optionBag` is applied directly to an `@override` helper `Operation` itself | `invalid-option-bag` (`onOverrideOperation`) | `warning` | Inform the author to apply operation-level `@optionBag` on the original service operation (paralleling `client-name-ineffective`). |
| Both `options.scope` and trailing positional `scope` are set with conflicting values | `conflicting-scope` (existing diagnostic) | `warning` | Handled by `resolveScopeFromOptions`; `options.scope` wins. |
| Invalid or misspelled language scope | `unsupported-scope` (existing rule) | `warning` | Handled automatically by `src/rules/unsupported-scope.ts`. |
| Explicit `optionBag.name` collides with another explicit `optionBag.name` or a model/enum/union/client name in the same namespace and scope | `duplicate-client-name` (existing validation) | `error` | Extend `validateClientNames` in `src/validations/types.ts` to check explicit `optionBag.name` entries against same-scope type names. |

## Emitter adoption contract

Emitters remain responsible for default options bag generation and default naming. When `sdkMethod.optionBag` is present, each emitter applies it as follows:

- **Go (`@azure-tools/typespec-go`)**: Always generates `method.optionalParamsGroup` (`packages/typespec-go/src/tcgcadapter/clients.ts`).
  - **Implicit mode (`optionBag.parameter === undefined`)**: If `optionBag.name` is defined, use it instead of `${prefix}${methodName}Options`, applying `ensureNameCase(name, sdkMethod.access === "internal")` unless `optionBag.isExactName` is `true`. `enabled: true` matches Go's default; `enabled: false` is ignored because Go methods always accept an options struct parameter.
  - **Explicit mode (`optionBag.parameter !== undefined`)**: Treat `optionBag.parameter` as `method.optionalParamsGroup` (using `optionBag.name`, `optionBag.isExactName`, and the model's `doc`/`summary` and properties) rather than synthesizing a separate `<Client><Method>Options` struct and evaporating the model. Omit the options bag model from `models.go` unless it is also referenced outside `optionBag.parameter`. If any other optional parameters remain outside `optionBag.parameter`, fold them into the options struct per Go conventions.
- **TypeScript/JavaScript (`@azure-tools/typespec-ts`)**: Always generates operation options (`getOperationOptionsName` in `packages/typespec-ts/src/modular/helpers/operation-helpers.ts`).
  - **Implicit mode**: If `optionBag.name` is defined, use it (applying interface casing unless `isExactName` is `true`) instead of `${prefix}${normalizeSdkName(operation, NameType.Interface)}OptionalParams`. `enabled: true` matches TypeScript's default; `enabled: false` is ignored because modular methods always accept an options bag extending `OperationOptions`.
  - **Explicit mode**: Emit the options bag interface named `optionBag.name` (extending `OperationOptions` and containing the properties of `optionBag.parameter.type`, plus any remaining optional parameters) as the method's `options` parameter (`parameter.name`), instead of nesting `parameter` inside a separate `<Method>OptionalParams`. Omit the model from `models/models.ts` unless it is also referenced outside `optionBag.parameter`.
- **Rust (`typespec-rust`)**: Always generates a per-operation options struct (`<Client><Method>Options`).
  - **Implicit mode**: If `optionBag.name` is defined, use it (respecting `isExactName`) instead of the default generated name. `enabled: true` matches Rust's default; `enabled: false` is ignored.
  - **Explicit mode**: Use `optionBag.parameter` and its model (`optionBag.name`, properties, and docs) as the method's options struct (including `ClientMethodOptions`) rather than synthesizing a second options struct.
- **Java (`@azure-tools/typespec-java`)**: Follows TypeSpec spread by default (`optionBag?.enabled === undefined`).
  - **Implicit mode**: When `optionBag.enabled === true`, emit an options bag class for the operation using `optionBag.name` (if set, respecting `isExactName`) or Java's default `<Method>Options` naming convention. When `optionBag.enabled === false`, keep discrete convenience method parameters, overriding any inherited namespace/interface `enabled: true`.
  - **Explicit mode**: Emit `optionBag.parameter` as the method's options bag class (`optionBag.name`, preserving parameter order and optionality from `method.parameters`), without treating it as a wire-serialized model unless it also carries wire serialization usage (`Json`/`Xml`).
- **C# (`typespec-csharp`)**: Follows the same contract as Java in both implicit mode (`enabled: true` emits a C# options class; `enabled: false` keeps flat parameters) and explicit mode (`optionBag.parameter` is emitted as the method's options class without JSON/XML serialization unless wire usage is also present). Because `csharp-model-suffix` skips models referenced by an `@optionBag` parameter and implicit options bags are not in `SdkPackage.models`, neither triggers `csharp-model-suffix`.
- **Python (`@azure-tools/typespec-python`)**: Idiomatically uses keyword arguments (`**kwargs`) and ignores implicit `optionBag` settings by default. In explicit mode (when `@override` is scoped to Python or unscoped), Python can either expose the explicit options bag parameter from `method.parameters` or flatten it into keyword arguments per Python SDK guidelines, using `optionBag.parameter` to distinguish it from a wire body model.
