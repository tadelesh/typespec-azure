# Layered Usage Design in TCGC

Tracks [Azure/typespec-azure#1941](https://github.com/Azure/typespec-azure/issues/1941), originating from the discussion in [Azure/typespec-azure#1887](https://github.com/Azure/typespec-azure/pull/1887).

## Background

TCGC currently stores all usage information on `SdkModelType`, `SdkEnumType`, `SdkUnionType`, and `SdkNullableType` in a single flat bitmask enum, `UsageFlags`. Originally, `UsageFlags` only captured coarse input/output direction. Over time, TCGC added wire formats (`Json`, `Xml`, `MultipartFormData`), input specializations (`JsonMergePatch`, `Spread`), output specializations (`Exception`, `LroInitial`, `LroPolling`, `LroFinalEnvelope`), and non-directional classifications (`ApiVersionEnum`, `External`) into the same flat enum.

### Current `UsageFlags` Audit

| Flag                | Bit       | Dimension        | Current Behavior and Inconsistency                                                                                                                                                                                 |
| ------------------- | --------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `None`              | `0`       | —                | Unused or orphan type excluded from `sdkPackage`.                                                                                                                                                                  |
| `Input`             | `1 << 1`  | Direction        | Set on request parameters, request bodies, server parameters, audience enums, and `@usage(Usage.input)`. Additive with `JsonMergePatch` and `MultipartFormData`, but excluded from the root `Spread` model.        |
| `Output`            | `1 << 2`  | Direction + Role | Set on regular response bodies, response headers, streams, LRO final results, and `@usage(Usage.output)`. **Excluded** when a type is only used as `Exception`, `LroInitial`, `LroPolling`, or `LroFinalEnvelope`. |
| `ApiVersionEnum`    | `1 << 3`  | Special role     | Enum-only classification for the service API version enum.                                                                                                                                                         |
| `JsonMergePatch`    | `1 << 4`  | Input role       | Always paired with `Input` and `Json`. Cannot distinguish "merge-patch only" from "both regular input and merge-patch".                                                                                            |
| `MultipartFormData` | `1 << 5`  | Wire format      | Non-propagating (`propagation: false`). Set on both multipart request and multipart response bodies, even though its JSDoc states "`Input` will also be set".                                                      |
| `Spread`            | `1 << 6`  | Input role       | Non-propagating (`propagation: false`). Excluded from `Input` on the spread wrapper itself while propagating `Input` to its properties.                                                                            |
| _(unused)_          | `1 << 7`  | —                | Historical gap in the 31-bit JavaScript bitmask.                                                                                                                                                                   |
| `Json`              | `1 << 8`  | Wire format      | Set for `application/json` payloads and `@usage(Usage.json)`. Overlaps partially with `serializationOptions.json`.                                                                                                 |
| `Xml`               | `1 << 9`  | Wire format      | Set for `application/xml` payloads and `@usage(Usage.xml)`. Overlaps partially with `serializationOptions.xml`.                                                                                                    |
| `Exception`         | `1 << 10` | Output role      | Split out of `Output`. Requires emitters to check `Output \| Exception` for error deserialization.                                                                                                                 |
| `LroInitial`        | `1 << 11` | Output role      | Split out of `Output`.                                                                                                                                                                                             |
| `LroPolling`        | `1 << 12` | Output role      | Split out of `Output`.                                                                                                                                                                                             |
| `LroFinalEnvelope`  | `1 << 13` | Output role      | Split out of `Output`.                                                                                                                                                                                             |
| `External`          | `1 << 14` | Special role     | Propagated from `@alternateType` external types to types referenced through them.                                                                                                                                  |

### Problems with the Current Flat Bitmask

1. **Overloaded `Output` semantics and input/output asymmetry**: `Output` simultaneously tries to mean "used as an output" and "used as a normal (non-error, non-LRO) output". `Exception`, `LroInitial`, `LroPolling`, and `LroFinalEnvelope` are mutually exclusive with `Output`, whereas `JsonMergePatch` is additive with `Input`, and `Spread` is excluded from `Input`. Emitters cannot rely on one consistent rule across input and output roles.
2. **Fragile emitter bitmask checks**: Emitters that need to answer "is this model ever received in a response?" must manually enumerate every output specialization. For example, `packages/typespec-ts/src/modular/helpers/visibility-helpers.ts` maintains a manual `responseUsageFlags = UsageFlags.Output | UsageFlags.Exception | UsageFlags.LroInitial | UsageFlags.LroPolling | UsageFlags.LroFinalEnvelope` mask. Every time TCGC adds a new output specialization (such as paged envelopes or SSE events), emitters silently drift until manually updated.
3. **Internal TCGC edge-case bugs**: Inside `packages/typespec-client-generator-core/src/types.ts`, `hasInputOrOutputUsage()` checks `(usage & (UsageFlags.Input | UsageFlags.Output)) !== 0`, which misses `Exception`-only and `Lro*`-only subtypes during `cleanupDiscriminatorForUnusedBase()`. Similarly, `getAllModels(context, { output: true })` misses `Exception` and `Lro*` models, and `isReadOnly(property)` strips only `UsageFlags.Input`, allowing input-only `JsonMergePatch` or wire-format flags to leak onto read-only properties.
4. **Conflation of orthogonal dimensions**: Direction (`Input`/`Output`), client-specific operation role (`Normal`, `Exception`, `LroInitial`, `JsonMergePatch`, `Spread`), wire serialization format (`Json`, `Xml`, `MultipartFormData`), and non-directional metadata (`ApiVersionEnum`, `External`) are independent concepts forced into one 31-bit integer.
5. **Poor extensibility**: JavaScript bitwise operations support at most 31 non-negative bit positions (15 are already allocated). Adding new roles (`PagedEnvelope`, `SseEvent`, `ClientInitialization`) or formats (`FormUrlEncoded`, `Binary`, `Text`) continues to bloat the flat enum and complicate every consumer check.

## Design Goals

- **Non-breaking additive rollout**: Introduce a new `usageInfo: SdkUsage` property (and `getUsageInfo()` helper) alongside the existing `usage: UsageFlags` property (and `getUsage()` helper), keeping the legacy `usage` bitmask populated and marked `@deprecated` so existing emitters continue working without a breaking change.
- **Orthogonal layers**: Separate native direction (Layer 1), client-specific input/output roles (Layer 2), wire serialization formats, and special non-directional classifications into independent, non-overlapping dimensions.
- **Strict Layer 1 / Layer 2 invariant**: Layer 1 direction (`Input` / `Output`) always reflects the presence of any corresponding Layer 2 role. Emitters asking coarse questions ("needs serializer?" / "is a response type?") never break when TCGC adds a new Layer 2 role.
- **Symmetric specialization**: Both `Input` and `Output` have explicit `Normal` vs specialized roles so emitters can distinguish "normal input" from "merge-patch only" or "spread only", just as they distinguish "normal output" from "LRO initial only" or "exception only".
- **Easy to use and JSON-serializable**: Use a plain TypeScript object of small bitmask enums paired with focused helper functions so the structure stays fast, idiomatic in TCGC, and trivially serializable for cross-process emitters (C#, Java, Python).
- **Zero breaking changes for TypeSpec authors**: Keep `@usage(Usage.input | Usage.output | Usage.json | Usage.xml)` in TypeSpec source-compatible.

## Proposed Layered Usage Design

```mermaid
flowchart TB
  SdkUsage["SdkUsage"]
  SdkUsage --> L1["Layer 1: direction (UsageDirectionFlags)<br/>Input | Output"]
  SdkUsage --> L2In["Layer 2: input (InputUsageFlags)<br/>Normal | JsonMergePatch | Spread"]
  SdkUsage --> L2Out["Layer 2: output (OutputUsageFlags)<br/>Normal | Exception | LroInitial | LroPolling | LroFinalEnvelope"]
  SdkUsage --> Fmt["Wire Format: format (SerializationFormatFlags)<br/>Json | Xml | MultipartFormData"]
  SdkUsage --> Spec["Special Role: special (SpecialUsageFlags)<br/>ApiVersionEnum | External"]

  L2In -. "non-zero implies Input" .-> L1
  L2Out -. "non-zero implies Output" .-> L1
```

### Type Definitions

```ts
/**
 * Layer 1: Native coarse direction indicating whether a type appears on the request side, response side, or both.
 */
export enum UsageDirectionFlags {
  None = 0,
  /** Type is used in at least one input role (`usage.input !== InputUsageFlags.None`). */
  Input = 1 << 0,
  /** Type is used in at least one output role (`usage.output !== OutputUsageFlags.None`). */
  Output = 1 << 1,
}

/**
 * Layer 2: Client-specific roles on the input (request) side.
 */
export enum InputUsageFlags {
  None = 0,
  /** Used as a regular input (request body, parameter, server parameter, audience enum, or `@usage(Usage.input)`). */
  Normal = 1 << 0,
  /** Used as an `application/merge-patch+json` request body. */
  JsonMergePatch = 1 << 1,
  /** Used as a spread parameter wrapper model (non-propagating; its properties receive `Normal`). */
  Spread = 1 << 2,
}

/**
 * Layer 2: Client-specific roles on the output (response) side.
 */
export enum OutputUsageFlags {
  None = 0,
  /** Used as a regular output (normal response body, response header, LRO final result, stream, or `@usage(Usage.output)`). */
  Normal = 1 << 0,
  /** Used as an error/exception response model (`@error` or `*` status code). */
  Exception = 1 << 1,
  /** Used as an LRO initial response body. */
  LroInitial = 1 << 2,
  /** Used as an LRO polling response body. */
  LroPolling = 1 << 3,
  /** Used as an LRO final envelope response body. */
  LroFinalEnvelope = 1 << 4,
}

/**
 * Orthogonal wire / serialization format usage.
 */
export enum SerializationFormatFlags {
  None = 0,
  /** Used with an `application/json` (or JSON-compatible) media type, or `@usage(Usage.json)`. */
  Json = 1 << 0,
  /** Used with an `application/xml` (or XML-compatible) media type, or `@usage(Usage.xml)`. */
  Xml = 1 << 1,
  /** Used as a `multipart/form-data` envelope (non-propagating). */
  MultipartFormData = 1 << 2,
}

/**
 * Non-directional special classifications that determine package inclusion or emitter behavior.
 */
export enum SpecialUsageFlags {
  None = 0,
  /** Service API version enum (`SdkEnumType` only). */
  ApiVersionEnum = 1 << 0,
  /** Referenced by an `@alternateType` external type. */
  External = 1 << 1,
}

/**
 * Structured multi-layer usage metadata attached to `SdkModelType`, `SdkEnumType`, `SdkUnionType`, and `SdkNullableType` via `usageInfo`.
 */
export interface SdkUsage {
  /** Layer 1: Coarse native direction. Always kept in sync with `input` and `output`. */
  direction: UsageDirectionFlags;
  /** Layer 2: Client-specific input roles. */
  input: InputUsageFlags;
  /** Layer 2: Client-specific output roles. */
  output: OutputUsageFlags;
  /** Orthogonal wire serialization formats. */
  format: SerializationFormatFlags;
  /** Non-directional special classifications. */
  special: SpecialUsageFlags;
}
```

### Property Placement and Deprecation on SDK Types

On `SdkModelType`, `SdkEnumType`, `SdkUnionType`, and `SdkNullableType`, TCGC adds `usageInfo` and deprecates `usage`:

```ts
export interface SdkModelType extends SdkTypeBase {
  // ...
  /**
   * @deprecated Use `usageInfo` instead. Kept synchronized with `usageInfo` for backward compatibility.
   */
  usage: UsageFlags;
  /** Structured multi-layer usage information for the type. */
  usageInfo: SdkUsage;
  // ...
}
```

Similarly, in `decorators.ts`, `getUsage()` remains unchanged and is marked `@deprecated`, while a new `getUsageInfo()` returns `SdkUsage`:

```ts
/** @deprecated Use `getUsageInfo` instead. */
export function getUsage(context: TCGCContext, entity: Model | Enum | Union): UsageFlags;

export function getUsageInfo(context: TCGCContext, entity: Model | Enum | Union): SdkUsage;
```

### Core Invariants

1. **Direction synchronization**: `(usage.direction & UsageDirectionFlags.Input) !== 0` if and only if `usage.input !== InputUsageFlags.None`. Likewise, `(usage.direction & UsageDirectionFlags.Output) !== 0` if and only if `usage.output !== OutputUsageFlags.None`. TCGC enforces this invariant inside its usage mutation helper so callers never update `direction` independently of `input`/`output`.
2. **Independent bit spaces**: Each enum starts at `1 << 0` with its own 31-bit budget. All flags within each enum remain pairwise orthogonal (`a & b === 0`).
3. **Symmetric exclusivity checks**: A model used _only_ in a specialized role has only that single bit set in its layer:
   - Merge-patch only: `usage.input === InputUsageFlags.JsonMergePatch && usage.output === OutputUsageFlags.None` (new capability — previously indistinguishable from regular + merge-patch input).
   - Spread wrapper only: `usage.input === InputUsageFlags.Spread && usage.output === OutputUsageFlags.None`.
   - LRO initial only: `usage.output === OutputUsageFlags.LroInitial && usage.input === InputUsageFlags.None`.
   - Exception only: `usage.output === OutputUsageFlags.Exception && usage.input === InputUsageFlags.None`.
4. **Future extensibility**: Adding new Layer 2 roles (for example `OutputUsageFlags.PagedEnvelope`, `OutputUsageFlags.SseEvent`, `InputUsageFlags.ClientInitialization`) or new wire formats (`SerializationFormatFlags.Binary`, `SerializationFormatFlags.FormUrlEncoded`) automatically preserves Layer 1 `UsageDirectionFlags.Input` / `UsageDirectionFlags.Output` without breaking existing coarse emitter checks.

### Complete Mapping from Legacy `UsageFlags`

| Legacy `UsageFlags` Scenario                                              | `direction`       | `input`                    | `output`           | `format`            | `special`        |
| ------------------------------------------------------------------------- | ----------------- | -------------------------- | ------------------ | ------------------- | ---------------- |
| Unused / orphan (`None`)                                                  | `None`            | `None`                     | `None`             | `None`              | `None`           |
| Regular JSON request (`Input \| Json`)                                    | `Input`           | `Normal`                   | `None`             | `Json`              | `None`           |
| Regular XML response (`Output \| Xml`)                                    | `Output`          | `None`                     | `Normal`           | `Xml`               | `None`           |
| Round-trip JSON (`Input \| Output \| Json`)                               | `Input \| Output` | `Normal`                   | `Normal`           | `Json`              | `None`           |
| JSON Merge Patch only (`Input \| Json \| JsonMergePatch`)                 | `Input`           | `JsonMergePatch`           | `None`             | `Json`              | `None`           |
| Both regular PUT and JSON Merge Patch (`Input \| Json \| JsonMergePatch`) | `Input`           | `Normal \| JsonMergePatch` | `None`             | `Json`              | `None`           |
| Multipart request body (`Input \| MultipartFormData`)                     | `Input`           | `Normal`                   | `None`             | `MultipartFormData` | `None`           |
| Multipart response body (`Output \| MultipartFormData`)                   | `Output`          | `None`                     | `Normal`           | `MultipartFormData` | `None`           |
| Spread wrapper model only (`Spread \| Json`)                              | `Input`           | `Spread`                   | `None`             | `Json`              | `None`           |
| Property type of spread wrapper (`Input \| Json`)                         | `Input`           | `Normal`                   | `None`             | `Json`              | `None`           |
| Error model (`Exception \| Json`)                                         | `Output`          | `None`                     | `Exception`        | `Json`              | `None`           |
| LRO initial response only (`LroInitial \| Json`)                          | `Output`          | `None`                     | `LroInitial`       | `Json`              | `None`           |
| LRO polling response (`LroPolling \| Json`)                               | `Output`          | `None`                     | `LroPolling`       | `Json`              | `None`           |
| LRO final envelope (`LroFinalEnvelope \| Json`)                           | `Output`          | `None`                     | `LroFinalEnvelope` | `Json`              | `None`           |
| LRO final result (`Output \| Json`)                                       | `Output`          | `None`                     | `Normal`           | `Json`              | `None`           |
| API version enum (`ApiVersionEnum`)                                       | `None`            | `None`                     | `None`             | `None`              | `ApiVersionEnum` |
| API version enum also used in query (`Input \| ApiVersionEnum`)           | `Input`           | `Normal`                   | `None`             | `None`              | `ApiVersionEnum` |
| Referenced only by external type (`External`)                             | `None`            | `None`                     | `None`             | `None`              | `External`       |
| Orphan with `@usage(Usage.json)` (`Json`)                                 | `None`            | `None`                     | `None`             | `Json`              | `None`           |

### Helper Utilities

Because `SdkUsage` is a plain JSON-serializable object (not a class instance), TCGC should export lightweight pure helper functions alongside `SdkUsage` to make common queries concise and consistent across emitters:

```ts
export function createEmptyUsage(): SdkUsage {
  return {
    direction: UsageDirectionFlags.None,
    input: InputUsageFlags.None,
    output: OutputUsageFlags.None,
    format: SerializationFormatFlags.None,
    special: SpecialUsageFlags.None,
  };
}

export function hasUsage(usage: SdkUsage): boolean {
  return (
    usage.direction !== UsageDirectionFlags.None ||
    usage.format !== SerializationFormatFlags.None ||
    usage.special !== SpecialUsageFlags.None
  );
}

export function isInputUsage(usage: SdkUsage): boolean {
  return (usage.direction & UsageDirectionFlags.Input) !== 0;
}

export function isOutputUsage(usage: SdkUsage): boolean {
  return (usage.direction & UsageDirectionFlags.Output) !== 0;
}

export function isOnlyInputUsage(usage: SdkUsage, flags: InputUsageFlags): boolean {
  return usage.input === flags && usage.output === OutputUsageFlags.None;
}

export function isOnlyOutputUsage(usage: SdkUsage, flags: OutputUsageFlags): boolean {
  return usage.output === flags && usage.input === InputUsageFlags.None;
}

export function isExternalOnlyUsage(usage: SdkUsage): boolean {
  return (
    usage.direction === UsageDirectionFlags.None &&
    (usage.special & SpecialUsageFlags.External) !== 0
  );
}
```

## Alternative Data Structures Considered

### 1. Bitmask Enums in `SdkUsage` vs String-Union Arrays / Sets

- **Bitmask enums (Recommended)**: Matches existing TCGC (`InitializedByFlags`, `UsageFlags`) and `@typespec/compiler` (`UsageFlags`) conventions, supports constant-time bitwise combination (`|`) and subset checks (`&`), avoids array deduplication overhead during recursive type-graph propagation, and serializes cleanly to JSON numbers.
- **String-union arrays (`output: ("normal" | "exception" | "lroInitial")[]`)**: More human-readable in raw JSON/YAML dumps and unbounded by 31 bits, but slower and more verbose to combine/query (`usage.output.includes(...)`), requires deduplication/canonical ordering on every merge, and diverges from TCGC's existing flags style. (Using `Set` is rejected because `Set` does not serialize to JSON.)

### 2. Explicit `direction` Field vs Implicit Layer 1

- **Explicit `direction` field (Recommended)**: Directly exposes Layer 1 in the data model (`usage.direction & UsageDirectionFlags.Input`), supports combined checks like `usage.direction === (UsageDirectionFlags.Input | UsageDirectionFlags.Output)` for round-trip types, and aligns directly with Issue #1941's two-layer mental model. Because TCGC computes and freezes `SdkUsage` internally through a single update helper, synchronization risk is contained to one function.
- **Implicit Layer 1 (omitting `direction`)**: Eliminates a derived field (`usage.input !== 0` means input; `usage.output !== 0` means output), making desynchronization structurally impossible. However, round-trip checks become two comparisons instead of one flag check, and serialized JSON snapshots no longer surface Layer 1 directly.

### 3. Shared `format` vs Per-Direction `inputFormat` / `outputFormat`

- **Shared `format` (Recommended)**: Matches both `@usage(Usage.json | Usage.xml)` (which is direction-agnostic) and `SdkModelType.serializationOptions` (`{ json?, xml?, multipart?, binary? }`, which is also model-level). Keeps `SdkUsage` flat and simple for the 99% case where a model uses the same wire format on input and output.
- **Per-direction formats**: Allows distinguishing a model sent as JSON on input and returned as XML on output so emitters can avoid generating unused serializers/deserializers. This can be evaluated as a follow-up if real services require asymmetric wire formats on the same model.

### 4. `SpecialUsageFlags` vs Dedicated Type Properties

- **Keep `SpecialUsageFlags` in `SdkUsage` (Recommended)**: `filterOutTypes()` in `src/types.ts` uses `type.usageInfo` as the single inclusion gate for `sdkPackage.models`, `sdkPackage.enums`, and `sdkPackage.unions`. Keeping `ApiVersionEnum` and `External` in `usageInfo.special` preserves uniform inclusion filtering (`hasUsage(type.usageInfo)`) and keeps `getUsageInfo()` comprehensive for enums and externally-referenced graphs.
- **Promote to dedicated properties (`SdkEnumType.isApiVersionEnum`, `SdkTypeBase.isExternalReference`)**: Prevents `ApiVersionEnum` from being syntactically representable on `SdkModelType`, but splits package-inclusion checks across multiple properties and complicates `updateUsageOrAccess()` propagation for `External`.

### 5. Single Bit-Partitioned Integer (Rejected)

Packing Layer 1, Layer 2, and format bits into disjoint ranges of one 32-bit integer preserves a primitive `number` type, but retains the 31-bit ceiling, imposes rigid bit budgets per layer, makes bitwise checks error-prone, and remains opaque during debugging.

## Propagation, Filtering, and Internal Semantics

### Additive Merging and Legacy Synchronization

`usageInfo` is the single source of truth inside TCGC. TCGC's internal `updateUsageOrAccess` accepts a partial usage patch (`Partial<Omit<SdkUsage, "direction">>`) instead of a single `UsageFlags` number, updates `type.usageInfo`, and immediately synchronizes the deprecated `type.usage` bitmask via `toLegacyUsageFlags()` so both properties stay consistent at all times without duplicating propagation logic:

```ts
export interface SdkUsagePatch {
  input?: InputUsageFlags;
  output?: OutputUsageFlags;
  format?: SerializationFormatFlags;
  special?: SpecialUsageFlags;
}

function mergeUsage(
  target: SdkModelType | SdkEnumType | SdkUnionType | SdkNullableType,
  patch: SdkUsagePatch,
): void {
  if (patch.input) {
    target.usageInfo.input |= patch.input;
    target.usageInfo.direction |= UsageDirectionFlags.Input;
  }
  if (patch.output) {
    target.usageInfo.output |= patch.output;
    target.usageInfo.direction |= UsageDirectionFlags.Output;
  }
  if (patch.format) {
    target.usageInfo.format |= patch.format;
  }
  if (patch.special) {
    target.usageInfo.special |= patch.special;
  }
  // Keep deprecated `usage` synchronized from the single source of truth.
  target.usage = toLegacyUsageFlags(target.usageInfo);
}
```

### Non-Propagating Flags

- **`InputUsageFlags.Spread`**: Applied only to the spread wrapper model (`propagation: false`). TCGC separately propagates `{ input: InputUsageFlags.Normal }` with `{ skipFirst: true }` to the spread wrapper's properties, matching current behavior while keeping `Spread` inside the `input` layer.
- **`SerializationFormatFlags.MultipartFormData`**: Applied only to the multipart envelope model (`propagation: false`), because child parts carry their own content types (`Json`, `Xml`, or binary).
- **`SpecialUsageFlags.ApiVersionEnum`**: Applied only to the service version enum.

### Read-Only Property Stripping

Today, `updateUsageOrAccess` strips `UsageFlags.Input` when recursing into a read-only property (`isReadOnly(property)`), which can still leak `JsonMergePatch` or input-only wire formats (`Json`/`Xml`) onto types reachable exclusively through read-only properties.

With `SdkUsagePatch`, when recursing across a read-only property:

1. Drop `patch.input` completely (`Normal`, `JsonMergePatch`, `Spread`).
2. If the incoming patch was input-only (`patch.input` set and neither `patch.output` nor `patch.special` set), stop propagation entirely so input-only `patch.format` does not leak to read-only property types.
3. Otherwise (for example, an `@usage(Usage.input | Usage.output | Usage.json)` override or an output-only pass), continue propagating the remaining `output`, `format`, and `special` fields.

### External Type Barrier

The existing external-type boundary in `updateUsageOrAccess` remains unchanged: when `type.external` is defined, only patches containing `special: SpecialUsageFlags.External` are applied and propagated; all `input`, `output`, and `format` patches are blocked.

### Internal TCGC Fixes Enabled by Layering

- **`cleanupDiscriminatorForUnusedBase()`**: Replace `(subtype.usage & (UsageFlags.Input | UsageFlags.Output)) !== 0` with `subtype.usageInfo.direction !== UsageDirectionFlags.None`. Discriminated subtypes used only in `Exception` or `Lro*` responses are no longer erroneously pruned.
- **`updateSpreadModelUsageAndAccess()`**: Check `isOnlyInputUsage(sdkType.usageInfo, InputUsageFlags.Spread)` to mark spread-only models `internal`.
- **`conflicting-multipart-model-usage` diagnostic**: Check `(sdkType.usageInfo.format & SerializationFormatFlags.MultipartFormData) !== 0` against `(sdkType.usageInfo.format & (SerializationFormatFlags.Json | SerializationFormatFlags.Xml)) !== 0`, keeping format conflict validation strictly within `SerializationFormatFlags`.
- **`getAllModels()` / `getAllReferencedTypes()`**: Update `filterOutTypes()` so:
  - `{ input: true, output: true }` (default) includes any type where `hasUsage(sdkType.usageInfo)` is true (preserving `ApiVersionEnum`, `External`, and format-only `@usage(Usage.json)` orphans).
  - `{ input: true, output: false }` matches `isInputUsage(sdkType.usageInfo)`.
  - `{ input: false, output: true }` matches `isOutputUsage(sdkType.usageInfo)` (fixing the gap where `Exception` and `Lro*` models were previously omitted).
  - `UsageFilteringOptions` can later accept optional Layer 2 filters (for example `inputUsage?: InputUsageFlags`, `outputUsage?: OutputUsageFlags`) without breaking existing callers.

### TypeSpec `@usage` Decorator Compatibility

No breaking change is required in `packages/typespec-client-generator-core/lib/decorators.tsp`. Existing TypeSpec specs using `@usage(Usage.input | Usage.output | Usage.json | Usage.xml)` continue to compile unchanged. Internally, `updateUsageOverride()` translates the decorator values into an `SdkUsagePatch`:

- `Usage.input` -> `{ input: InputUsageFlags.Normal }`
- `Usage.output` -> `{ output: OutputUsageFlags.Normal }`
- `Usage.json` -> `{ format: SerializationFormatFlags.Json }`
- `Usage.xml` -> `{ format: SerializationFormatFlags.Xml }`

If future scenarios require spec authors to override Layer 2 roles (for example `Usage.exception` or `Usage.jsonMergePatch`), new members can be added to the TypeSpec `Usage` enum and mapped directly to the corresponding Layer 2 flags.

## Concrete Emitter Impact Examples

### 1. Checking Whether a Model Is Any Response Type (`typespec-ts`)

**Before** (`packages/typespec-ts/src/modular/helpers/visibility-helpers.ts`):

```ts
const responseUsageFlags =
  UsageFlags.Output |
  UsageFlags.Exception |
  UsageFlags.LroInitial |
  UsageFlags.LroPolling |
  UsageFlags.LroFinalEnvelope;

if ((model.usage & responseUsageFlags) === 0) {
  // not a response model
}
```

**After**:

```ts
if (!isOutputUsage(model.usageInfo)) {
  // not a response model (automatically stays accurate as new OutputUsageFlags are added)
}
```

### 2. Checking LRO-Only vs Public Output Models

**Before**:

```ts
const isLroInitialOnly =
  (model.usage & UsageFlags.LroInitial) !== 0 &&
  (model.usage & (UsageFlags.Input | UsageFlags.Output | UsageFlags.Exception)) === 0;
```

**After**:

```ts
const isLroInitialOnly = isOnlyOutputUsage(model.usageInfo, OutputUsageFlags.LroInitial);
const isNormalOutput = (model.usageInfo.output & OutputUsageFlags.Normal) !== 0;
```

### 3. Skipping Spread-Only and External-Only Models (`typespec-go`)

**Before** (`packages/typespec-go/src/tcgcadapter/types.ts`):

```ts
if (
  (modelType.usage & tcgc.UsageFlags.Spread) !== 0 &&
  (modelType.usage & tcgc.UsageFlags.Input) === 0 &&
  (modelType.usage & tcgc.UsageFlags.Output) === 0
) {
  continue;
}

const isExternalOnly =
  (type.usage & tcgc.UsageFlags.External) !== 0 &&
  (type.usage & (tcgc.UsageFlags.Input | tcgc.UsageFlags.Output)) === 0;
```

**After**:

```ts
if (isOnlyInputUsage(modelType.usageInfo, tcgc.InputUsageFlags.Spread)) {
  continue;
}

const isExternalOnly = isExternalOnlyUsage(type.usageInfo);
```

### 4. Distinguishing Merge-Patch-Only vs Regular + Merge-Patch Models

**Before**: Not possible — both cases produce `UsageFlags.Input | UsageFlags.Json | UsageFlags.JsonMergePatch`.

**After**:

```ts
const isMergePatchOnly = isOnlyInputUsage(model.usageInfo, InputUsageFlags.JsonMergePatch);
const isUsedInMergePatch = (model.usageInfo.input & InputUsageFlags.JsonMergePatch) !== 0;
const isUsedAsRegularInput = (model.usageInfo.input & InputUsageFlags.Normal) !== 0;
```

## Compatibility and Deprecation Plan

Introducing `usageInfo: SdkUsage` as a new property alongside the existing `usage: UsageFlags` property makes this change **fully backward-compatible** for all TCGC consumers (C#, Python, Java, TypeScript, Go, and third-party emitters).

### Backward-Compatibility Guarantees

- `SdkModelType.usage`, `SdkEnumType.usage`, `SdkUnionType.usage`, `SdkNullableType.usage`, `UsageFlags`, and `getUsage()` remain present, functional, and marked `@deprecated` with JSDoc pointing to `usageInfo` and `getUsageInfo()`.
- Existing emitters do not need coordinated changes to adopt the TCGC release that introduces `usageInfo`. Each emitter can migrate incrementally from `usage` to `usageInfo` on its own schedule.
- Legacy `UsageFlags` is frozen: future Layer 2 roles (for example `PagedEnvelope` or `SseEvent`) and new wire formats are added only to `SdkUsage` enums, not backported into the deprecated `UsageFlags` bitmask.

### Deriving Legacy `usage` from `usageInfo`

TCGC uses one deterministic internal mapper (`toLegacyUsageFlags`) to keep `type.usage` synchronized with `type.usageInfo`, matching the exact semantics of the legacy flat bitmask:

```ts
function toLegacyUsageFlags(usage: SdkUsage): UsageFlags {
  let flags = UsageFlags.None;
  if ((usage.input & (InputUsageFlags.Normal | InputUsageFlags.JsonMergePatch)) !== 0) {
    flags |= UsageFlags.Input;
  }
  if ((usage.input & InputUsageFlags.JsonMergePatch) !== 0) {
    flags |= UsageFlags.JsonMergePatch;
  }
  if ((usage.input & InputUsageFlags.Spread) !== 0) {
    flags |= UsageFlags.Spread;
  }
  if ((usage.output & OutputUsageFlags.Normal) !== 0) {
    flags |= UsageFlags.Output;
  }
  if ((usage.output & OutputUsageFlags.Exception) !== 0) {
    flags |= UsageFlags.Exception;
  }
  if ((usage.output & OutputUsageFlags.LroInitial) !== 0) {
    flags |= UsageFlags.LroInitial;
  }
  if ((usage.output & OutputUsageFlags.LroPolling) !== 0) {
    flags |= UsageFlags.LroPolling;
  }
  if ((usage.output & OutputUsageFlags.LroFinalEnvelope) !== 0) {
    flags |= UsageFlags.LroFinalEnvelope;
  }
  if ((usage.format & SerializationFormatFlags.Json) !== 0) {
    flags |= UsageFlags.Json;
  }
  if ((usage.format & SerializationFormatFlags.Xml) !== 0) {
    flags |= UsageFlags.Xml;
  }
  if ((usage.format & SerializationFormatFlags.MultipartFormData) !== 0) {
    flags |= UsageFlags.MultipartFormData;
  }
  if ((usage.special & SpecialUsageFlags.ApiVersionEnum) !== 0) {
    flags |= UsageFlags.ApiVersionEnum;
  }
  if ((usage.special & SpecialUsageFlags.External) !== 0) {
    flags |= UsageFlags.External;
  }
  return flags;
}
```

### Deprecation Timeline and Implementation Phases

1. **Design review**: Align TCGC and first-party emitter owners (C#, Python, Java, TypeScript, Go) on the `usageInfo` property name, `SdkUsage` shape, and `Spread` Layer 1 semantics.
2. **Additive TCGC release**: Add the layered enums, `SdkUsage`, `usageInfo`, `getUsageInfo()`, and usage helper functions; mark `usage`, `UsageFlags`, and `getUsage()` as `@deprecated`; keep `usage` synchronized from `usageInfo` via `toLegacyUsageFlags()`; update internal TCGC checks and tests; update `website/src/content/docs/docs/libraries/typespec-client-generator-core/guideline.md`.
3. **Incremental emitter migration**: Migrate first-party emitters (`typespec-ts`, `typespec-go`, C#, Python, Java) from `usage` to `usageInfo` independently, removing manual composite masks such as `responseUsageFlags`.
4. **Future cleanup**: Remove the deprecated `usage` property, `UsageFlags` enum, and `getUsage()` helper only after first-party emitters have migrated and at least two minor releases have shipped with deprecation notices.

## Open Questions

1. **New property name**: Is `usageInfo` the preferred property name (matching TCGC's `licenseInfo` and `pollingInfo` conventions), or is another name such as `usageDetails` preferred?
2. **Should `InputUsageFlags.Spread` set Layer 1 `UsageDirectionFlags.Input`?** Setting `direction |= Input` keeps the Layer 1/Layer 2 invariant universal and symmetric with `OutputUsageFlags.LroInitial` setting `Output`. The trade-off is that emitters using `isInputUsage(usageInfo)` without filtering `Spread` will see spread-only models unless they check `usageInfo.input & ~InputUsageFlags.Spread` or `access`.
3. **Should `UsageDirectionFlags` be stored as `usageInfo.direction` or derived via helpers?** Keeping `usageInfo.direction` explicitly makes Layer 1 visible in serialized JSON and convenient for round-trip checks, while omitting it eliminates any derived field.
4. **Should `ApiVersionEnum` remain in `SpecialUsageFlags` or move to `SdkEnumType.isApiVersionEnum`?** Keeping it in `SpecialUsageFlags` keeps `hasUsage()` uniform for `sdkPackage.enums` filtering, whereas a dedicated boolean avoids exposing an enum-only flag on models and unions.
5. **Do emitters need per-direction wire formats (`inputFormat` / `outputFormat`) now?** If any language emitter needs to skip generating an XML serializer when a model is JSON-only on input and XML-only on output, `format` could be split per direction before introducing `usageInfo`.
