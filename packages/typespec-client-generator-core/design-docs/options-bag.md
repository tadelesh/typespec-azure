# Operation Options Bag Configuration and Naming

Tracks [Azure/typespec-azure#2370](https://github.com/Azure/typespec-azure/issues/2370): configuring operation options bag generation and customizing options bag names in `@azure-tools/typespec-client-generator-core` (TCGC).

## Background

In generated client SDKs, optional per-operation parameters (and SDK-level request settings such as cancellation, retry, or polling intervals) are often grouped into a synthesized options bag type (for example, `PetStoreClientGetPetOptions` in Go, `GetPetOptionalParams` in TypeScript, or `GetPetOptions` in Java, C#, and Rust).

Today, TCGC has three gaps around options bags:

1. **No operation options bag metadata in TCGC.** `SdkServiceMethodBase` exposes `parameters: SdkMethodParameter[]`, but carries no metadata indicating whether an operation should synthesize an options bag or what it should be named. Each emitter independently invents its own naming formula (`${prefix}${methodName}Options` in Go, `${prefix}${MethodName}OptionalParams` in TypeScript), and spec authors have no way in `client.tsp` to rename a generated options bag for brownfield compatibility, name-collision avoidance, or ergonomics.
2. **No declarative opt-in or opt-out per namespace, interface, or operation.** By default, TypeSpec spread (`...MyParams`) flattens properties into `SdkMethod.parameters`, and TCGC preserves that flat parameter list ("spread is spread"). Emitters that default to flat positional signatures (such as Java and C#) have no lightweight way to opt a namespace, operation group, or operation into options-bag generation without manually redefining models and `@override` signatures for every operation.
3. **Double-wrapping when grouping parameters with `@override`.** When a spec author uses `@override` to bundle parameters into a custom model parameter (for example `op search(@path indexName: string, options?: SearchOptions)`), TCGC treats `SearchOptions` as an ordinary `SdkModelType` in `sdkPackage.models`. Emitters that always generate operation options bags (Go, TypeScript, Rust) then wrap `options` inside a second synthesized options bag (for example `ClientSearchOptions.Options *SearchOptions`).

Separately, client initialization options bags are already represented in TCGC on `SdkClientType.clientInitialization: SdkClientInitializationType`, which has `name`, `isGeneratedName`, and `isExactName`. However, renaming a client options bag currently requires defining a named `parameters` model for `@clientInitialization`, and `isExactName` is not yet wired through `createSdkClientInitializationType`.

## Goals and Non-Goals

### Goals

- Preserve the default rule: spread stays spread, and existing emitters keep their exact current behavior when `@optionsBag` is not used.
- Allow spec authors to enable (or disable) operation options bag generation at `Namespace`, `Interface`, or `Operation` granularity with standard TCGC language scoping.
- Allow spec authors to explicitly name an operation's options bag, including preserving exact casing via `exact()`.
- Allow spec authors to mark an operation parameter (in particular on an `@override` signature) whose type is a `Model` with `@optionsBag` so it acts as the method's options bag with custom parameter membership, without leaking into `sdkPackage.models` or double-wrapping in Go, TypeScript, or Rust.
- Expose minimal, emitter-friendly options bag metadata on `SdkServiceMethodBase` without breaking existing `method.parameters`, `methodParameterSegments`, or `sdkPackage.models`.
- Provide a clean companion path to rename client initialization options bags via `@clientInitialization` without introducing ambiguity on `Namespace` or `Interface` targets.

### Non-Goals

- Automatically turning TypeSpec spread models (`...Model`) into options bags by default.
- Mutating flat `SdkServiceMethod.parameters` into a synthetic `SdkModelType` when `@optionsBag` is applied at the `Namespace`, `Interface`, or `Operation` level, or adding synthesized options bag types to `SdkPackage.models`.
- Customizing low-level protocol method option types (`RequestContext` in C#, `RequestOptions` in Java).

## TypeSpec Decorator API

### `@optionsBag` for Operation Options Bags

Following TCGC's typed options bag convention established in [decorator-options-migration.md](./decorator-options-migration.md) (`DecoratorOptions`), `@optionsBag` accepts a single optional `valueof OptionsBagOptions` argument that extends `DecoratorOptions`:

```typespec
namespace Azure.ClientGenerator.Core;

/**
 * Configuration options for the `@optionsBag` decorator.
 * Inherits `scope` from `DecoratorOptions` to target specific language emitters.
 */
model OptionsBagOptions extends DecoratorOptions {
  /**
   * Whether to generate an options bag for the target operation or descendant operations.
   * Defaults to `true` when `@optionsBag` is applied.
   * Set to `false` on an `Operation`, `Interface`, or `Namespace` to override an inherited setting. Not valid on `ModelProperty` targets.
   */
  enabled?: boolean;

  /**
   * Explicit name for the generated operation options bag (for example `"MyOperationOptions"` or `exact("MyOperation_Options")`).
   * Valid on `Operation` and `ModelProperty` targets. Omit to use the default generated name (for `Operation`) or the parameter model's name (for `ModelProperty`).
   */
  name?: string;
}

extern dec optionsBag(
  target: Namespace | Interface | Operation | ModelProperty,
  options?: valueof OptionsBagOptions
);
```

Because `OptionsBagOptions extends DecoratorOptions` and is passed as a value object (`#{ ... }`):

- Every call site is unambiguous: there is no empty-string `""` placeholder for default naming and no ambiguity between a bag name string and a language scope string.
- TCGC's existing `normalizeScope()` helper reads `options.scope` directly without new scope-parsing logic.
- TCGC's existing `unsupported-scope` linter rule automatically validates `options.scope` on `ObjectValue` arguments named `options`.
- There is no legacy positional `scope` argument, avoiding `conflicting-scope` edge cases.

### Usage Examples

All scenarios from `#2370` plus opt-out and exact casing:

```typespec
import "@azure-tools/typespec-client-generator-core";

using Azure.ClientGenerator.Core;

// 1. Default behavior: spread is spread (no @optionsBag applied).
// Java/C#/Python follow the flat parameter list; Go/TS/Rust use their language-default options bags.

// 2. Enable options bag generation for an entire namespace in Java using default naming.
@@optionsBag(MyNamespace, #{ scope: "java" });

// 3. Opt out a single simple operation under that namespace in Java.
@@optionsBag(MyNamespace.ping, #{ enabled: false, scope: "java" });

// 4. Enable options bag generation for a single operation in Rust using default naming.
@@optionsBag(MyNamespace.myOperation, #{ scope: "rust" });

// 5. Explicitly rename an operation's options bag in Go.
@@optionsBag(MyNamespace.myOperation, #{ name: "MyOperationOptions", scope: "go" });

// 6. Explicitly rename an operation's options bag with exact casing in Go.
@@optionsBag(MyNamespace.myOperation, #{ name: exact("MyOperation_Options"), scope: "go" });

// 7. Enable options bag on an interface (operation group) and override one operation's name.
@@optionsBag(MyNamespace.Pets, #{ scope: "java" });
@@optionsBag(MyNamespace.Pets.list, #{ name: "ListPetsOptions", scope: "java" });

// 8. Inline decorator syntax for all languages with default or explicit name.
@optionsBag
op search(@query q?: string, @query top?: int32): SearchResult;

@optionsBag(#{ name: "FilterItemsOptions" })
op filterItems(@query filter?: string, @query top?: int32): Item[];
```

### Parameter-Level `@optionsBag` with `@override`

When an author needs explicit control over which parameters belong in an operation's options bag (for example, grouping only a subset of optional parameters, including a required parameter inside the options bag, or sharing a single options model across operations), `@optionsBag` can be placed directly on a `Model`-typed parameter of an `@override` (or regular) operation:

```typespec
// main.tsp
@service
namespace MyService {
  op search(
    @path indexName: string,
    @query filter?: string,
    @query top?: int32,
    @header ifMatch?: string,
  ): SearchResult;
}

// client.tsp
namespace MyCustomizations {
  model SearchOptions {
    @query filter?: string;
    @query top?: int32;
    @header ifMatch?: string;
  }

  // Mark `options` as the operation's options bag rather than a regular input model parameter.
  op search(
    @path indexName: string,
    @optionsBag options?: SearchOptions,
  ): SearchResult;

  @@override(MyService.search, MyCustomizations.search);
}
```

Name resolution for a parameter-level `@optionsBag` follows this precedence:

1. `options.name` on `@optionsBag` (normalized with `normalizeExactName()`, `isGeneratedName: false`), allowing a per-operation or per-scope rename even when a model is reused.
2. `getLibraryName(context, param.type)` when the parameter's model is named (setting `isGeneratedName: false` and `isExactName: isExactClientName(context, param.type)`), so `@clientName` and `exact()` on `SearchOptions` are honored automatically.
3. Default `${pascalCase(method.name)}Options` (`isGeneratedName: true`, `isExactName: false`) when the parameter uses an anonymous inline model (for example `@optionsBag options?: { @query filter?: string; @query top?: int32 }`).

Example with scoped rename on a parameter-level `@optionsBag`:

```typespec
op search(
  @path indexName: string,
  @optionsBag(#{ name: "CustomSearchOptions", scope: "go" })
  @optionsBag(#{ scope: "!go" })
  options?: SearchOptions,
): SearchResult;

@@override(MyService.search, MyCustomizations.search);
```

### Companion Renaming for Client Options Bags

`@optionsBag` applies exclusively to **operation** options bags so that decorating a `Namespace` or `Interface` never creates ambiguity between cascading operation defaults and renaming the client constructor's own options bag.

Client initialization options bags are owned by `@clientInitialization` and represented by `SdkClientInitializationType`. To let authors rename a client options bag without defining a dummy `parameters` model, `ClientInitializationOptions` can add an optional `name?: string` property:

```typespec
model ClientInitializationOptions extends DecoratorOptions {
  parameters?: Model;
  initializedBy?: EnumMember | Union;
  /**
   * Explicit name for the generated client options bag (for example `"CustomServiceClientOptions"` or `exact("Custom_ClientOptions")`).
   * Takes precedence over the `parameters` model name when both are specified.
   */
  name?: string;
}
```

Example:

```typespec
@@clientInitialization(MyService, {
  name: "CustomServiceOptions",
  scope: "go",
});
```

In `createSdkClientInitializationType`, name resolution follows this precedence:

1. `ClientInitializationOptions.name` (normalized with `normalizeExactName()`, setting `isGeneratedName: false` and `isExactName` accordingly).
2. `getLibraryName(context, initializationOptions.parameters)` when `initializationOptions.parameters` is a named model (setting `isGeneratedName: false` and `isExactName: isExactClientName(context, initializationOptions.parameters)`).
3. Default `${client.name}Options` (`isGeneratedName: true`, `isExactName: false`).

Emitters that generate client options types (such as `typespec-go` and `typespec-ts`) should honor `client.clientInitialization.name` when `!client.clientInitialization.isGeneratedName`, preserving exact casing when `isExactName` is `true`.

## Inheritance, Precedence, and Resolution Rules

### Lexical Hierarchy Resolution

When resolving `@optionsBag` for an `Operation`, TCGC checks from most specific to least specific, extending the resolution order established by `@convenientAPI` and `@protocolAPI` (`getConvenientOrProtocolValue` in `src/decorators.ts`):

1. A parameter of the effective operation (`getOverriddenClientMethod(context, operation) ?? operation`) decorated with `@optionsBag` in the active scope.
2. The original `Operation` itself.
3. The enclosing `Interface` (`operation.interface`), if any.
4. The enclosing `Namespace` chain (`operation.namespace`, then `currentNamespace.namespace`, ...).

The first target in this chain that has an applicable scoped entry for the active emitter determines the effective configuration. A parameter-level `@optionsBag` overrides inherited `Interface` or `Namespace` defaults; specifying both a parameter-level `@optionsBag` and an operation-level `@optionsBag` on the same operation in the same scope is reported as a conflict (`invalid-options-bag`).

### Scope Precedence

`@optionsBag` stores its data with TCGC's standard `setScopedDecoratorData` and reads it with `getScopedDecoratorData` (keyed by a single state symbol `optionsBagKey` storing `{ enabled: boolean; name?: string }`):

- **Same target, different scopes:** Entries for distinct scopes (for example `"go"` and `"java"`) are stored independently.
- **Same target, specific vs. unscoped:** A language-specific scope (for example `"go"`) overrides an unscoped declaration on the same target. A negated scope (for example `"!python"`) excludes that emitter from the unscoped declaration on that target.
- **Same target, repeated same scope:** Standard TCGC last-write-wins behavior applies; no duplicate-decorator diagnostic is added.
- **Cross-level scoping:** Because `getScopedDecoratorData` returns `undefined` when a target has no entry matching the current emitter, an operation-level `@optionsBag` scoped to `"go"` does **not** shadow a namespace-level `@optionsBag` scoped to `"java"`. For `"java"`, lookup on the operation returns `undefined` and continues walking up to the namespace.
- **Opt-out at a narrower level:** Setting `enabled: false` on an `Operation` (or nested `Namespace` / `Interface`) returns `{ enabled: false }` for that scope and stops the hierarchy walk, canceling any ancestor `enabled: true`.

### Interactions with Other TCGC Features

- **`@clientName` on the operation:** When `optionsBag` is enabled without an explicit `name`, TCGC derives the default name from the operation's effective SDK method name (`getLibraryName(context, operation)`), so `@clientName("fetchPet")` produces `FetchPetOptions`. When an explicit `optionsBag.name` is provided, that explicit name takes precedence.
- **`exact()`:** `options.name` is normalized with `normalizeExactName()` (the same helper used by `@clientName` and `@clientServiceAudience`). Wrapping a name in `exact("...")` sets `isExactName: true` and strips the internal exact-name marker from `name`.
- **`@override`:** Operation-level `@optionsBag` must be applied to the **original** service operation, matching `@clientName`. Applying operation-level `@optionsBag` to an omitted `@override` replacement operation produces a warning in `validateMethods`. By contrast, parameter-level `@optionsBag` is applied directly to the grouped `Model`-typed parameter on the `@override` operation signature, because that parameter only exists on the override.
- **Model usage for parameter-level `@optionsBag`:** When a `Model` is referenced only as the type of an `@optionsBag`-marked parameter, TCGC does not apply `UsageFlags.Input` to that wrapper model (it propagates `UsageFlags.Input` only to nested property types via `updateUsageOrAccess(..., { skipFirst: true })`, mirroring how `UsageFlags.Spread` is handled in `src/types.ts`). As a result, pure options bag wrapper models do not appear as regular wire models in `sdkPackage.models`. If another operation also uses the same model as a wire body or response model, its regular `UsageFlags` and `sdkPackage.models` entry remain intact.
- **`@client` and `@clientLocation`:** Operations aliased into a `@client` interface (`op getPet is MyService.getPet;`) have that `@client` interface as their enclosing `operation.interface` and inherit `@optionsBag` from it. Operations relocated via `@clientLocation` retain their lexical `operation.interface` / `operation.namespace` unless annotated directly on the operation.
- **Method kinds (Basic, Paging, LRO, LRO+Paging):** Because `optionsBag` is resolved in `getSdkBasicServiceMethod` and lives on `SdkServiceMethodBase`, it applies uniformly to `basic`, `paging`, `lro`, and `lropaging` methods.
- **Protocol vs. convenience methods:** `@optionsBag` applies to the generated operation options bag on the client/convenience method signature. Protocol methods continue to use each language's runtime request options type (`RequestContext` in C#, `RequestOptions` in Java).
- **Versioning:** Decorator state lives on the TypeSpec declarations and is resolved during method construction on TCGC's mutated type graph, so `@added`, `@removed`, and `@renamedFrom` work without special handling.

## TCGC Type Graph Representation

### Interface Changes (`src/interfaces.ts`)

Add `SdkOptionsBag` and an optional `optionsBag` property on `SdkServiceMethodBase<TServiceOperation>`:

```ts
/**
 * Metadata describing an operation's synthesized options bag.
 * Present on a method when `@optionsBag` enables options bag generation or overrides its name for the current emitter.
 */
export interface SdkOptionsBag {
  /**
   * Name of the options bag type.
   * When `isGeneratedName` is `false`, this is the explicit name from `@optionsBag` or from the named model of a parameter-level `@optionsBag`.
   * When `isGeneratedName` is `true`, this is the TCGC default generated name (`${pascalCase(method.name)}Options`).
   */
  name: string;
  /** Whether `name` was generated by TCGC rather than explicitly specified by the author or by a named options model. */
  isGeneratedName: boolean;
  /** Whether `name` should be used verbatim without emitter casing transformations (set via `exact()`). */
  isExactName: boolean;
  /**
   * The `SdkMethodParameter` marked with parameter-level `@optionsBag`, if any.
   * Present only when `@optionsBag` targets an operation parameter (for example on an `@override` signature).
   * When present, its `type` (`SdkModelType`) defines the explicit member parameters of the options bag, and `methodParameterSegments` continues to map through `[parameter, property]`.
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
   * Operation options bag configuration resolved from `@optionsBag`.
   * Undefined when no `@optionsBag` is active for this method (or when disabled via `enabled: false`), in which case emitters apply their language default.
   */
  optionsBag?: SdkOptionsBag;
}
```

### Why `method.parameters` and `sdkPackage.models` Stay Unchanged

- For `Namespace`, `Interface`, and `Operation` targets, `method.parameters` continues to hold all flat non-client `SdkMethodParameter` entries, preserving 100% compatibility with `methodParameterSegments`, `pagingMetadata` (`continuationTokenParameterSegments`, `pageSizeParameterSegments`, `nextLinkReInjectedParametersSegments`), and `examples`.
- For parameter-level `@optionsBag` (including with `@override`), `method.parameters` keeps the declared `SdkMethodParameter` (`options?: SearchOptions`) and `method.optionsBag.parameter` references that exact `SdkMethodParameter` object. Existing `findMappingWithPath` logic in `src/http.ts` already produces `[options, SearchOptions.filter]` segments with zero changes, while emitters recognize `method.optionsBag.parameter` as the options bag rather than a regular model argument.
- Emitters already own which SDK-level fields belong inside an options bag alongside service parameters (for example, TypeScript extends `OperationOptions` and adds `updateIntervalInMs` / `contentType`; Go embeds/adds optional method params while excluding `accept` and adapting binary `contentType`; Rust embeds `ClientMethodOptions`).
- An operation options bag is a client-side signature grouping, not a wire serialization schema, so pure options bag types do not belong in `sdkPackage.models`.

### Example TCGC IR Output

Given:

```typespec
@service
namespace PetStore {
  op getPet(@path id: string, @query expand?: string): Pet;
  op listPets(@query filter?: string, @query top?: int32): Pet[];
  op deletePet(@path id: string): void;
}

@@optionsBag(PetStore, #{ scope: "java" });
@@optionsBag(PetStore.deletePet, #{ enabled: false, scope: "java" });
@@optionsBag(PetStore.listPets, #{ name: "ListPetsCustomOptions", scope: "go" });
@@optionsBag(PetStore.getPet, #{ name: exact("GetPet_Opts"), scope: "go" });
```

For `emitterName: "java"`:

```yaml
methods:
  - kind: basic
    name: getPet
    optionsBag:
      name: GetPetOptions
      isGeneratedName: true
      isExactName: false
  - kind: basic
    name: listPets
    optionsBag:
      name: ListPetsOptions
      isGeneratedName: true
      isExactName: false
  - kind: basic
    name: deletePet
    # optionsBag omitted (disabled via enabled: false)
```

For `emitterName: "go"`:

```yaml
methods:
  - kind: basic
    name: getPet
    optionsBag:
      name: GetPet_Opts
      isGeneratedName: false
      isExactName: true
  - kind: basic
    name: listPets
    optionsBag:
      name: ListPetsCustomOptions
      isGeneratedName: false
      isExactName: false
  - kind: basic
    name: deletePet
    # optionsBag omitted (Go uses its default PetStoreClientDeletePetOptions)
```

For parameter-level `@optionsBag` with `@override` (`MyCustomizations.search` above):

```yaml
# SearchOptions is not added to sdkPackage.models unless also used as a wire model.
methods:
  - kind: basic
    name: search
    isOverride: true
    parameters:
      - &p1
        kind: method
        name: indexName
        optional: false
      - &p2
        kind: method
        name: options
        optional: true
        type:
          kind: model
          name: SearchOptions
          properties:
            - &f1 { kind: property, name: filter, optional: true }
            - &f2 { kind: property, name: top, optional: true }
            - &f3 { kind: property, name: ifMatch, optional: true }
    optionsBag:
      name: SearchOptions
      isGeneratedName: false
      isExactName: false
      parameter: *p2
    operation:
      parameters:
        - kind: path
          name: indexName
          methodParameterSegments: [[*p1]]
        - kind: query
          name: filter
          methodParameterSegments: [[*p2, *f1]]
        - kind: query
          name: top
          methodParameterSegments: [[*p2, *f2]]
        - kind: header
          name: ifMatch
          methodParameterSegments: [[*p2, *f3]]
```

## Emitter Adoption Contract

Emitters interpret `method.optionsBag` according to three states:

1. **`method.optionsBag` is `undefined`:** Use the emitter's language default (no change from existing behavior).
2. **`method.optionsBag` is present with `isGeneratedName: true`:** Generate an options bag for the method. Emitters with an established idiomatic naming convention (such as Go's `<Client><Method>Options` or TypeScript's `<Group><Method>OptionalParams`) keep their idiomatic default name; emitters opting in for the first time (such as Java or C#) use `optionsBag.name` (applying standard language casing and any namespace/client disambiguation needed).
3. **`method.optionsBag` is present with `isGeneratedName: false`:** Generate an options bag using `optionsBag.name`. Apply standard language casing/visibility conventions when `isExactName` is `false`, or emit `optionsBag.name` verbatim without casing transformations when `isExactName` is `true`.

| Emitter | `optionsBag` absent (default) | `isGeneratedName: true` | `isGeneratedName: false` (`isExactName: false`) | `isGeneratedName: false` (`isExactName: true`) |
| --- | --- | --- | --- | --- |
| **Go** (`typespec-go`) | Generate `<Client><Method>Options` (existing behavior) | Generate `<Client><Method>Options` | Generate `ensureNameCase(optionsBag.name, isInternal)` | Generate `optionsBag.name` verbatim |
| **TypeScript** (`typespec-ts`) | Generate `<Group><Method>OptionalParams` (existing behavior) | Generate `<Group><Method>OptionalParams` | Generate `normalizeName(optionsBag.name, NameType.Interface)` | Generate `optionsBag.name` verbatim |
| **Rust** (`typespec-rust`) | Generate `<Client><Method>Options` (or per emitter default) | Generate `<Client><Method>Options` | Generate PascalCase `optionsBag.name` | Generate `optionsBag.name` verbatim |
| **Java** (`typespec-java`) | Flat positional parameters (no options bag) | Generate options class with `optionsBag.name` (PascalCase) | Generate options class with `optionsBag.name` (PascalCase) | Generate options class with `optionsBag.name` verbatim |
| **C#** (`typespec-csharp`) | Flat positional parameters with default values | Generate options class with `optionsBag.name` (PascalCase) | Generate options class with `optionsBag.name` (PascalCase) | Generate options class with `optionsBag.name` verbatim |
| **C++** (`typespec-cpp`) | Generate `<Method>Options` (existing behavior) | Generate `<Method>Options` | Generate PascalCase `optionsBag.name` | Generate `optionsBag.name` verbatim |
| **Python** (`typespec-python`) | Keyword-only arguments (`*, ...`) | Keyword-only arguments (or emitter-defined opt-in if added) | Ignored unless Python adopts options bag classes | Ignored unless Python adopts options bag classes |

### Concrete Emitter Integration Examples

- **Go (`packages/typespec-go/src/tcgcadapter/clients.ts`):** In `populateMethod`, if `sdkMethod.optionsBag && !sdkMethod.optionsBag.isGeneratedName`, compute `optionalParamsGroupName` via `helpers.getEffectiveName({ name: sdkMethod.optionsBag.name, isExactName: sdkMethod.optionsBag.isExactName, access: sdkMethod.access })` instead of `${prefix}${methodName}Options`. When `sdkMethod.optionsBag?.parameter` is set, lift the properties of `parameter.type` directly into `method.optionalParamsGroup` instead of emitting a nested field on a second options struct, and keep all other method parameters as positional arguments.
- **TypeScript (`packages/typespec-ts/src/modular/helpers/operation-helpers.ts` and `build-operations.ts`):** In `getOperationOptionsName`, if `operation.optionsBag && !operation.optionsBag.isGeneratedName`, return `normalizeSdkName(operation.optionsBag, NameType.Interface)` instead of `${prefix}${normalizeSdkName(operation, NameType.Interface)}OptionalParams`. When `operation.optionsBag?.parameter` is set, populate the generated `OptionalParams` interface from `parameter.type.properties` (extending `OperationOptions`) rather than nesting `options?: SearchOptions`, and read values from `options.<prop>` via `methodParameterSegments`.
- **Java (`typespec-java`) and C# (`typespec-csharp`):** When `method.optionsBag` is present without `parameter`, group optional non-client method parameters into a generated options class named `method.optionsBag.name` (respecting `isExactName`), while keeping required parameters positional. When `method.optionsBag.parameter` is present, emit the options class from `parameter.type` using `method.optionsBag.name` and keep remaining parameters positional.

## Validation and Diagnostics

TCGC should reuse existing diagnostics and linter rules where possible and add a single focused diagnostic for `@optionsBag`-specific misuse:

| Case | Diagnostic Code | Severity | Behavior |
| --- | --- | --- | --- |
| `name` is empty or whitespace-only (including `exact("")`) | `invalid-options-bag` | `error` | Ignore the invalid `name` override and report error; authors omit `name` to request the default generated name. |
| `name` is set on a `Namespace` or `Interface` target | `invalid-options-bag` | `error` | Reject setting a single literal name on a container that can hold multiple operations. |
| Both `enabled: false` and `name` are set on the same call | `invalid-options-bag` | `warning` | Honor `enabled: false` and ignore `name`. |
| `enabled: false` is set on a `ModelProperty` target | `invalid-options-bag` | `error` | Reject; omitting `@optionsBag` already leaves the parameter as an ordinary method parameter. |
| `@optionsBag` is applied to a `ModelProperty` that is not an operation parameter, is not typed as a `Model`, or is directly decorated with `@body` | `invalid-options-bag` | `error` | Reject; parameter-level `@optionsBag` requires an operation parameter whose type is a non-`@body` `Model`. |
| More than one parameter on the same operation has `@optionsBag` in the active scope | `invalid-options-bag` | `error` | Reject; an operation can have at most one options bag parameter per scope. |
| Both operation-level `@optionsBag` (directly on the operation) and parameter-level `@optionsBag` are active in the same scope | `invalid-options-bag` | `error` | Reject ambiguous configuration; keep options bag metadata on either the operation or its parameter. |
| Operation-level `@optionsBag` is applied to an `@override` replacement operation | `invalid-options-bag` | `warning` | Reported in `validateMethods` (parallel to `client-name-ineffective`); tell the author to target the original operation (parameter-level `@optionsBag` on the override's parameters is allowed). |
| Explicit `optionsBag.name` (`!isGeneratedName`) collides with another explicit `optionsBag.name` or a model name in the same client/namespace | `duplicate-client-name` | `error` | Extend `validateNamesUnderNamespaces` in `src/context.ts` to validate explicit options bag names against model names and sibling explicit options bag names in the same namespace. |
| Unsupported emitter identifier in `options.scope` | `unsupported-scope` (linter rule) | `warning` | Covered automatically by `src/rules/unsupported-scope.ts` because the parameter is named `options` with an `ObjectValue` `scope` property. |

For companion `ClientInitializationOptions.name`, empty/whitespace values report `invalid-options-bag` (or `empty-client-name` if generalized), and explicit client options bag names participate in the same `duplicate-client-name` collision check within the client's namespace.

## TCGC Implementation Plan

1. **TypeSpec declarations (`lib/decorators.tsp`):** Add `OptionsBagOptions extends DecoratorOptions` and `extern dec optionsBag(target: Namespace | Interface | Operation | ModelProperty, options?: valueof OptionsBagOptions)`. Optionally add `name?: string` to `ClientInitializationOptions`.
2. **Decorator storage & resolution (`src/decorators.ts`):** Add `optionsBagKey`, `$optionsBag` (validating `name` on containers, empty `name`, `enabled: false` + `name`, and `ModelProperty` constraints, then storing via `setScopedDecoratorData`), `getParameterOptionsBagOptions(context, param)`, and `getOptionsBagOptions(context, operation)` walking `operation -> operation.interface -> operation.namespace`.
3. **IR types (`src/interfaces.ts`):** Add `SdkOptionsBag` (including optional `parameter?: SdkMethodParameter`) and `optionsBag?: SdkOptionsBag` on `SdkServiceMethodBase`.
4. **Type pass (`src/types.ts`):** In `updateTypesFromOperation`, when processing `(overriddenClientMethod ?? operation).parameters`, detect a parameter with active `@optionsBag` and call `updateUsageOrAccess(context, UsageFlags.Input, sdkType, { skipFirst: true })` so nested property types receive input usage without adding a pure options bag wrapper model to `sdkPackage.models`.
5. **Method construction (`src/methods.ts`):** Resolve `optionsBag` in `getSdkBasicServiceMethod`, checking for an `@optionsBag`-decorated parameter on `override ?? operation` first (validating single-parameter and conflict rules), then falling back to `getOptionsBagOptions(context, operation)`.
6. **Client initialization (`src/clients.ts`):** Update `createSdkClientInitializationType` to resolve `ClientInitializationOptions.name` and `getLibraryName`/`isExactClientName` on `initializationOptions.parameters`.
7. **Validation & diagnostics (`src/lib.ts`, `src/diagnostics/invalid-options-bag.md`, `src/validations/methods.ts`, `src/context.ts`):** Register `invalid-options-bag`, warn on operation-level `@optionsBag` placed on `@override` targets, and extend `validateNamesUnderNamespaces` for explicit options bag name collisions.
8. **Tests (`packages/typespec-client-generator-core/test/`):** Add focused tests for namespace/interface/operation cascading, `enabled: false` opt-out, parameter-level `@optionsBag` with `@override` (including `sdkPackage.models` exclusion, shared wire model retention, anonymous inline models, and `methodParameterSegments`), scope precedence and cross-level isolation, explicit naming and `exact()`, `@clientName` composition, all method kinds (basic/paging/LRO), `duplicate-client-name`, `unsupported-scope`, and invalid usage diagnostics.

## Alternatives Considered

### 1. Positional `(target, name?, scope?)` with `""` Sentinel (Original `#2370` Sketch)

```typespec
@@optionBag(MyNamespace, "", "java");
@@optionBag(MyOperation, "", "rust");
@@optionBag(MyOperation, "MyOperationOptions", "go");
```

**Why not chosen:** Passing `""` as a magic sentinel for "use default name" is error-prone and inconsistent with TCGC's `empty-client-name` rule. Making `name` optional while keeping `scope` positional creates ambiguity between a bag name and a language scope (for example, `@@optionBag(MyOp, "go")`). It also cannot cleanly express `enabled: false` or grow future settings without adding more positional parameters.

### 2. Separate `options` and Trailing `scope` Arguments

```typespec
extern dec optionsBag(
  target: Namespace | Interface | Operation,
  options?: valueof OptionsBagOptions,
  scope?: valueof DecoratorOptions | string
);
```

**Why not chosen:** Enabling options bags for a namespace or operation with default naming would require an empty dummy object just to pass a scope (`@@optionsBag(MyNamespace, #{}, "java")`). Embedding `scope` inside `OptionsBagOptions extends DecoratorOptions` aligns with `#5254`, eliminates dummy `{}` placeholders, and prevents `conflicting-scope` errors.

### 3. Using `@@optionsBag(MyNamespace, #{ name: "..." })` to Rename Client Options Bags

**Why not chosen:** A `@service` namespace or `@client` interface is both a container of operations and a client definition. Using `@optionsBag` on a namespace to cascade operation-level `enabled` while using `name` on the same decorator and target to rename the client constructor's options bag conflates two distinct concepts. Keeping operation options bags on `@optionsBag` and client options bags on `@clientInitialization` keeps each decorator's target semantics unambiguous.

### 4. Mutating Flat `method.parameters` into a Synthetic `SdkModelType` or Duplicating a `parameters` List

**Why not chosen:** Mutating flat `method.parameters` for `Namespace`, `Interface`, or `Operation`-level `@optionsBag` would break Go, TypeScript, and Rust emitters that already partition `method.parameters` into required positional arguments and options bag fields alongside SDK-injected properties (`OperationOptions`, `updateIntervalInMs`, `ClientMethodOptions`), and would complicate `methodParameterSegments` and `pagingMetadata`. Similarly, duplicating a `parameters` array on `SdkOptionsBag` risks disagreeing with emitter-specific handling of synthetic `contentType`/`accept` headers and `clientDefaultValue` parameters. When authors need custom parameter grouping, parameter-level `@optionsBag` with `@override` links directly to the declared `SdkMethodParameter` without mutating flat methods.

### 5. Overloading `@clientName` to Rename Options Bags

**Why not chosen:** `@clientName` applied to an `Operation` already renames the client method itself, and an operation's options bag has no standalone TypeSpec declaration to decorate with `@clientName`.

## Open Questions

1. **Empty options bags for opt-in emitters (Java / C#):** When `@optionsBag` is applied at the `Namespace` level for Java or C#, should operations that have zero optional parameters still generate an empty options class (for forward compatibility, as Go and TypeScript do), or omit the options parameter?
2. **Client options bag renaming timeline:** Should adding `ClientInitializationOptions.name?: string` ship in the same implementation PR as `@optionsBag`, or as a separate follow-up PR?
3. **Shared options models across multiple operations:** When two operations use parameter-level `@optionsBag` referencing the same named model (for example `SharedSearchOptions`), should `duplicate-client-name` allow sharing the same model reference across operations so emitters can emit one shared options type?
