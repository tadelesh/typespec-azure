# Operation options bag configuration and naming

Tracks [Azure/typespec-azure#2370](https://github.com/Azure/typespec-azure/issues/2370): configuring operation options bag generation and customizing synthesized options bag type names in `@azure-tools/typespec-client-generator-core` (TCGC).

## Background

Client SDK emitters differ in how they translate spread or optional TypeSpec operation parameters into client method signatures:

- **Always-options-bag languages (Go, TypeScript/JavaScript, Rust)**: Every client method receives a synthesized options bag type for optional parameters and transport/request options (for example, `PetStoreClientGetPetOptions` in Go, `GetPetOptionalParams` in TypeScript, and `PetStoreClientGetPetOptions` in Rust), even when the operation has zero optional parameters.
- **Spread-by-default languages (Java, C#)**: Convenience methods follow TypeSpec parameter spreading directly and emit discrete parameters by default, unless an operation, interface, or namespace opts into an options bag.
- **Keyword-argument languages (Python)**: Methods use keyword-only arguments (`**kwargs`) and do not synthesize per-operation options bag classes.

Today, spec authors hit two gaps:

1. **No way to rename an emitter-synthesized options bag**: Because the options bag type is synthesized by the emitter rather than declared as a TypeSpec `model`, authors cannot attach `@clientName` to it. Applying `@clientName` to the `Operation` renames the method itself (`SdkServiceMethod.name`), which breaks callers when only the options bag name needs to change (for example, to resolve a collision with a service model, shorten an unwieldy generated name, or maintain compatibility with a prior SDK release).
2. **No way to toggle options bag generation for spread-by-default languages**: Authors cannot opt a namespace, interface, or operation into (or out of) options bag generation for languages like Java or C# without manually restructuring every operation via `@override`.

### Why existing decorators do not solve this

- **`@clientName`**: Renames the decorated TypeSpec entity itself (`SdkServiceMethod.name` on an `Operation`). It cannot name a secondary synthesized type without overloading its 1-to-1 semantics or colliding with method renames in the same scope.
- **`@override`**: Replaces `SdkServiceMethod.parameters` by wrapping parameters in a hand-authored customization model. This requires duplicating parameters and keeping them synchronized whenever the service adds new optional parameters. In Go (`packages/typespec-go/src/tcgcadapter/clients.ts`), optional properties of a grouped model still move into the method's synthesized `optionalParamsGroup`, so `@override` does not rename the options bag struct. In TypeScript (`packages/typespec-ts/src/modular/helpers/operation-helpers.ts`), a grouped optional model becomes a nested property inside `<Method>OptionalParams` rather than renaming `<Method>OptionalParams`. `@override` also cannot rename options bags for operations that have no optional parameters.
- **`@clientInitialization`**: Applies only to client-level initialization (`SdkClientInitializationType`, such as `<Client>Options`), not per-operation options bags.

## Goals and non-goals

### Goals

- Allow renaming an operation's synthesized options bag per language or across languages without renaming the operation or duplicating parameters, including `exact(...)` support to suppress emitter casing transformations.
- Allow enabling or disabling options bag generation at the `Namespace`, `Interface`, or `Operation` level using standard TCGC hierarchy precedence and language scopes.
- Keep `enabled` and `name` orthogonal so renaming an options bag across languages does not force spread-by-default emitters to switch away from spread.
- Preserve each emitter's default parameter-passing convention and default options bag naming strategy when no override applies.
- Expose resolved metadata on `SdkServiceMethodBase` without mutating `SdkServiceMethod.parameters`, `methodParameterSegments`, or `SdkPackage.models`.
- Reuse existing TCGC infrastructure (`setScopedDecoratorData`, `getScopedDecoratorData`, `DecoratorOptions`, `normalizeExactName`, `unsupported-scope`, and `validateClientNames`).

### Non-goals

- Changing client-level options bag naming (`SdkClientInitializationType.name`), which remains under `@clientInitialization`.
- Replacing `@override` for arbitrary parameter restructuring, reordering, type replacement, or grouping required parameters into domain models.
- Standardizing one cross-language default options bag name format (for example, TypeScript uses `*OptionalParams` while Go, Rust, Java, and C# use `*Options`).
- Requiring Python or other keyword-argument languages to emit options bag classes.

## TypeSpec decorator design

Add `OptionBagOptions` and `@optionBag` in `Azure.ClientGenerator.Core` (`packages/typespec-client-generator-core/lib/decorators.tsp`):

```typespec
namespace Azure.ClientGenerator.Core;

/**
 * Configuration options for operation options bag generation and naming.
 */
model OptionBagOptions {
  /**
   * Whether to generate an options bag for the target operation(s).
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
 * Configures options bag generation and naming for client methods.
 * When applied to a namespace or interface, `enabled` propagates to all operations within that scope unless overridden on a closer interface or operation.
 * `name` is valid only when applied to an `Operation`.
 *
 * @param target The target operation, interface, or namespace.
 * @param options Options controlling whether an options bag is generated and/or its explicit type name.
 * @param scope Specifies the target language emitters. Accepts a scope string or `DecoratorOptions`.
 */
extern dec optionBag(
  target: Operation | Interface | Namespace,
  options: valueof OptionBagOptions,
  scope?: valueof DecoratorOptions | string
);
```

### Design rationale

- **Typed options object instead of positional string with `""` sentinel**: Issue #2370 sketched `@@optionBag(MyNamespace, "", "java")` because TypeSpec cannot omit a middle positional argument before `scope`. Using `valueof OptionBagOptions` removes the error-prone `""` sentinel, supports explicit opt-out (`enabled: false`), and allows future fields (such as parameter-selection mode or documentation overrides) without breaking signatures.
- **Orthogonal `enabled` and `name`**: `enabled` has no implicit default that changes depending on whether `name` is present. Passing `#{ name: "CustomOptions" }` without `enabled` renames the options bag for every emitter that generates one without accidentally flipping spread-by-default languages (Java, C#) into options bag mode. Passing `#{ enabled: true, name: "CustomOptions" }` enables and names the options bag in one declaration.
- **Consistent with modern TCGC decorators**: Follows the `(target, options: valueof <OptionsModel>, scope?: valueof DecoratorOptions | string)` shape used by `@clientServiceAudience` and the `DecoratorOptions` migration (`design-docs/decorator-options-migration.md`). This integrates directly with `setScopedDecoratorData`, `getScopedDecoratorData`, and the existing `unsupported-scope` linter rule.

### Usage examples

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
@@optionBag(MyNamespace.myOperation, #{ enabled: true, name: "MyOperationOptions" }, #{ scope: "java" });

// Preserve exact casing on the options bag name.
@@optionBag(MyNamespace.myOperation, #{ name: exact("HTTPGetOptions") }, "go");
```

## Resolution semantics and precedence

### Independent scoped storage

Store `enabled` and `name` under two separate state symbols (`optionBagEnabledKey` and `optionBagNameKey`) via `setScopedDecoratorData`, matching `@clientServiceAudience`:

- Setting `enabled` in one declaration or scope does not overwrite `name` from another declaration or scope, and vice versa.
- Each field independently follows standard TCGC scope precedence (`setScopedDecoratorData` / `getScopedDecoratorData`): explicit positive scope > negation scope > unscoped, with later declarations of the same specificity winning.

### Hierarchy precedence for `enabled`

Resolution of `enabled` mirrors `getConvenientOrProtocolValue` in `packages/typespec-client-generator-core/src/decorators.ts`:

1. Check `optionBagEnabledKey` on the `Operation` itself.
2. If undefined and `operation.interface` exists, check `operation.interface`.
3. If still undefined, walk `operation.namespace` up to the root namespace (innermost namespace wins).
4. If no declaration applies for the active emitter scope, `enabled` resolves to `undefined` (use the emitter's default behavior).

Hierarchy resolution follows the operation's **declaration** interface and namespace chain (consistent with `@convenientAPI`, `@protocolAPI`, and `@overrideApiVersion`), not a destination client assigned via `@clientLocation` or a separate `@client` wrapper.

### Operation-only resolution for `name`

`name` is resolved only on the `Operation` itself (`getScopedDecoratorData(context, optionBagNameKey, operation)`). It does not inherit from enclosing `Interface` or `Namespace` declarations because sharing a single static type name across multiple operations causes type name collisions.

### Interactions with other TCGC features

- **`exact()`**: `name` is normalized with `normalizeExactName(rawName)` (consistent with `@clientName`, `@clientLocation`, and `@clientServiceAudience`), stripping the internal marker and setting `isExactName: true`.
- **`@override`**: `@optionBag` must be applied to the original service `Operation`, not to the override helper operation. When both `@override` and `@optionBag` target the same operation, they compose cleanly: `@override` shapes `SdkServiceMethod.parameters`, while `@optionBag` populates `SdkServiceMethodBase.optionBag`.
- **Operation templates (`op foo is Template<...>`)**: TypeSpec copies decorators onto instantiated operations, and `@@optionBag(MyNamespace.foo, ...)` augments the concrete operation directly.
- **`@access(Access.internal)`**: `optionBag` does not change method accessibility. Emitters that encode visibility via identifier casing (such as Go unexported names when `method.access === "internal"`) apply their visibility casing to `optionBag.name` unless `optionBag.isExactName` is `true`.

## TCGC type graph representation

Add `SdkOptionBag` and an optional `optionBag` property to `SdkServiceMethodBase` in `packages/typespec-client-generator-core/src/interfaces.ts` (inherited by `SdkBasicServiceMethod`, `SdkPagingServiceMethod`, `SdkLroServiceMethod`, and `SdkLroPagingServiceMethod`):

```ts
export interface SdkOptionBag {
  /**
   * Explicit options bag generation toggle resolved from Operation > Interface > Namespace.
   * - `true`: generate an options bag for this method.
   * - `false`: do not generate an options bag for this method.
   * - `undefined`: not explicitly specified; emitter uses its language default.
   */
  enabled?: boolean;

  /**
   * Explicit custom type name for the synthesized options bag, if specified on the operation.
   * Undefined when the emitter should use its default options bag naming strategy.
   */
  name?: string;

  /**
   * Whether `name` was wrapped with `exact()` and must be used as-is without casing transformations.
   */
  isExactName: boolean;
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

- Resolve `enabled` via hierarchy lookup (`Operation` > `Interface` > `Namespace` chain).
- Resolve `rawName` on `operation` and normalize with `normalizeExactName`.
- If `enabled === undefined` and no valid `name` override exists, omit `optionBag` (`undefined`).
- If `enabled === false` and a `name` override also exists on the same operation for the active scope, report a warning diagnostic (see below) and omit `name` so emitters see `{ enabled: false, isExactName: false }`.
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

## Diagnostics and validation

Reuse existing TCGC diagnostics and rules wherever possible, and add a single focused diagnostic for invalid `@optionBag` usage:

| Condition | Diagnostic code | Severity | Behavior |
| --- | --- | --- | --- |
| `options.name` is empty or whitespace-only | `invalid-option-bag` (`emptyName`) | `warning` | Ignore `name`; retain `enabled` if specified. |
| `options.name` is specified on a `Namespace` or `Interface` | `invalid-option-bag` (`nameOnNonOperation`) | `warning` | Ignore `name`; retain `enabled` if specified. |
| Neither `enabled` nor `name` is specified in `options` | `invalid-option-bag` (`emptyOptions`) | `warning` | Ignore the decorator call. |
| Resolved `enabled` is `false` while `name` is also specified on the operation for the same scope | `invalid-option-bag` (`nameWhenDisabled`) | `warning` | Emit `optionBag: { enabled: false, isExactName: false }` and ignore `name`. |
| `@optionBag` is applied to an `@override` helper operation | `invalid-option-bag` (`onOverrideOperation`) | `warning` | Inform the author to apply `@optionBag` on the original service operation (paralleling `client-name-ineffective`). |
| Invalid or misspelled language scope | `unsupported-scope` (existing rule) | `warning` | Handled automatically by `src/rules/unsupported-scope.ts`. |
| Explicit `optionBag.name` collides with another explicit `optionBag.name` or a model/enum/union/client name in the same namespace and scope | `duplicate-client-name` (existing validation) | `error` | Extend `validateClientNames` in `src/validations/types.ts` to check explicit `optionBag.name` entries against same-scope type names. |

## Emitter adoption contract

Emitters remain responsible for default options bag generation and default naming. When `sdkMethod.optionBag` is present, each emitter applies it as follows:

- **Go (`@azure-tools/typespec-go`)**: Always generates `method.optionalParamsGroup` (`packages/typespec-go/src/tcgcadapter/clients.ts`). If `sdkMethod.optionBag?.name` is defined, use it instead of `${prefix}${methodName}Options`, applying `ensureNameCase(name, sdkMethod.access === "internal")` unless `sdkMethod.optionBag.isExactName` is `true`. `enabled: true` matches Go's default; `enabled: false` is ignored because Go methods always accept an options struct parameter.
- **TypeScript/JavaScript (`@azure-tools/typespec-ts`)**: Always generates operation options (`getOperationOptionsName` in `packages/typespec-ts/src/modular/helpers/operation-helpers.ts`). If `sdkMethod.optionBag?.name` is defined, use it (applying interface casing unless `isExactName` is `true`) instead of `${prefix}${normalizeSdkName(operation, NameType.Interface)}OptionalParams`. `enabled: true` matches TypeScript's default; `enabled: false` is ignored because modular methods always accept an options bag extending `OperationOptions`.
- **Rust (`typespec-rust`)**: Always generates a per-operation options struct (`<Client><Method>Options`). If `sdkMethod.optionBag?.name` is defined, use it (respecting `isExactName`) instead of the default generated name. `enabled: true` matches Rust's default; `enabled: false` is ignored.
- **Java (`@azure-tools/typespec-java`)**: Follows TypeSpec spread by default (`optionBag?.enabled === undefined`). When `optionBag?.enabled === true`, emits an options bag class for the operation using `optionBag.name` (if set, respecting `isExactName`) or Java's default `<Method>Options` naming convention. When `optionBag?.enabled === false`, keeps discrete convenience method parameters, overriding any inherited namespace/interface `enabled: true`.
- **C# (`typespec-csharp`)**: Follows the same opt-in/opt-out contract as Java (`enabled: true` emits a C# options class named `optionBag.name` or the default `<Method>Options`; `enabled: false` keeps flat parameters). Because the options bag is not added to `SdkPackage.models`, it does not trigger the `csharp-model-suffix` linter rule.
- **Python (`@azure-tools/typespec-python`)**: Idiomatically uses keyword arguments (`**kwargs`) and ignores `optionBag` by default.

## Alternatives considered

### 1. Positional string signature (`@@optionBag(target, name?, scope?)`)

The initial sketch in #2370 proposed `@@optionBag(MyNamespace, "", "java")` and `@@optionBag(MyOperation, "MyOperationOptions", "go")`.

- **Why rejected**: TypeSpec cannot omit a middle optional parameter when supplying `scope`, forcing `""` as a sentinel for "use default name". This conflicts with TCGC's convention that empty names are invalid, cannot express opt-out (`enabled: false`), and cannot grow new fields without breaking changes.

### 2. Two separate decorators (`@optionBag` + `@optionBagName`)

Splitting toggling and naming into `@optionBag(target: Operation | Interface | Namespace, flag?: boolean, scope?)` and `@optionBagName(target: Operation, name: string, scope?)`.

- **Trade-offs**: Gives compile-time enforcement that `name` only targets `Operation`, and mirrors the older `@convenientAPI` + `@clientName` split. However, it fragments closely related configuration across two decorators, requires two separate declarations to enable and name an options bag for Java or C#, and is less extensible than an options object. It remains a clean fallback if reviewers strongly prefer compile-time target restriction over a single unified options model.

### 3. Overloading `@clientName` with a target kind option

Extending `@clientName` (for example, `@@clientName(MyOperation, "MyOperationOptions", #{ target: "optionBag", scope: "go" })`).

- **Why rejected**: `@clientName` only renames and cannot express enabling/disabling options bags on namespaces or interfaces. It also breaks `@clientName`'s 1-to-1 target mapping and conflicts with `clientNameKey` when both an operation and its options bag are renamed in the same scope.

### 4. Synthesizing an `SdkModelType` in `SdkServiceMethod.parameters` and `SdkPackage.models`

Having TCGC wrap operation parameters into a synthetic `SdkModelType` and rewrite `SdkServiceMethod.parameters` and `methodParameterSegments`.

- **Why rejected**:
  - Emitters disagree on which parameters belong in an options bag (for example, Go includes only optional parameters plus transport/SSE fields, while required parameters remain positional).
  - Replacing `SdkServiceMethod.parameters` breaks Go (creates a `paramGroup` alongside `optionalParamsGroup`) and TypeScript (nests the synthetic model inside `<Method>OptionalParams` instead of renaming it).
  - Operations with zero optional parameters still synthesize options bags in Go, TypeScript, and Rust and need renaming even with no parameters to wrap.
  - Injecting a method-signature wrapper into `SdkPackage.models` pollutes wire-serialization model generation.

### 5. Having TCGC synthesize a default `optionBag.name` string (`isGeneratedName: true`)

Computing a default name like `${client.name}${method.name}Options` in TCGC whenever `name` is omitted.

- **Why rejected**: Emitters have incompatible default naming conventions: TypeScript uses `*OptionalParams`, Go drops the client prefix under `single-client` and adds `Begin` for LROs, and Java/C# typically omit the client prefix (`<Method>Options`). Leaving `name` as `undefined` when unspecified cleanly delegates default naming to each emitter.

## Implementation plan

1. **TCGC (`@azure-tools/typespec-client-generator-core`)**:
   - Declare `OptionBagOptions` and `@optionBag` in `lib/decorators.tsp` and regenerate `generated-defs/`.
   - Implement `$optionBag` and `getOptionBag` in `src/decorators.ts` using `setScopedDecoratorData` / `getScopedDecoratorData` and export `$optionBag` in `src/tsp-index.ts`.
   - Add `SdkOptionBag` and `SdkServiceMethodBase.optionBag` in `src/interfaces.ts` and populate `optionBag` inside `getSdkBasicServiceMethod` in `src/methods.ts`.
   - Register `invalid-option-bag` in `src/lib.ts` with diagnostic documentation under `src/diagnostics/invalid-option-bag.md`, and extend `validateClientNames` in `src/validations/types.ts` for explicit `optionBag.name` collisions.
   - Add unit tests covering scope precedence, hierarchy inheritance (`Operation` > `Interface` > `Namespace`), `exact()`, `@override` composition, LRO/paging methods, and diagnostics.
   - Update `website/src/content/docs/docs/libraries/typespec-client-generator-core/guideline.md`, `04method.mdx`, and `09renaming.mdx`.
2. **Emitter adoption**:
   - Adopt `sdkMethod.optionBag?.name` and `isExactName` in `packages/typespec-go` and `packages/typespec-ts` in this repository.
   - Coordinate adoption in `typespec-rust`, `typespec-java`, and `typespec-csharp` emitters.

## Open questions for design review

1. **Single decorator vs. split decorators**: Confirm whether `@optionBag(target, #{ enabled?, name? }, scope?)` is preferred over separate `@optionBag(target, flag?, scope?)` and `@optionBagName(target, name, scope?)` decorators.
2. **Parameter membership in opt-in languages (Java, C#)**: When `enabled: true` is set on a spread operation in Java or C#, should the generated options bag contain only optional parameters (matching Go, TypeScript, and Rust) or all spread parameters (including required ones), or should a future `OptionBagOptions` field control this?
3. **Client-level options renaming**: Should renaming client initialization options (`SdkClientInitializationType.name`, such as `<Client>Options` or `<Client>OptionalParams`) without adding parameters be handled separately (for example, via a `name?: string` field on `ClientInitializationOptions` in `@clientInitialization`)?
4. **LRO and paging secondary options types**: Confirm that `optionBag.name` on an LRO or paging operation names the primary method options type (such as `ClientBeginCreateOptions` or `ClientListOptions`), and whether any emitter requires customizing additional secondary options types per operation.
