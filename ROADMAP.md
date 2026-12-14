# Pool Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Safer lifecycle

- `Destroy` of an object that is idle in the pool removes it from the pool, so a later `Get` can no longer return a destroyed object.
- `DestroyAll` optionally destroys active objects too (today it destroys only idle ones and forgets the active ones).
- Objects destroyed by the pool because `MaximumSize` was reached are no longer tracked as released.
- `PoolService.Initialize` guard: a second call logs a warning instead of creating a second set of pools and a second `PoolParent`.
- `PoolService.Dispose()`: destroys all pools and the `PoolParent` (scene-scoped services, tests).

## 1.3.0 — Validation and editor

- Validate every `PoolDatum` in `Initialize` with clear messages (missing/unresolvable `ClassType`, `MaximumSize` < 1, missing prefab or component, Mono/pure mismatch, duplicate types) instead of reflection exceptions.
- `PoolDatumDrawer`: "None" entry and a warning box when no type is stored, filter the type list by *Is Mono*, show namespaces for same-named types, correct property height.
- `[Min(1)]` on `MaximumSize` and sensible defaults for new entries.

## 1.4.0 — Convenience API

- `GetMono<T>(Vector3 position, Quaternion rotation, Transform parent = null)` overloads.
- `TryGetMono<T>` / `TryGetPure<T>` and `HasPool<T>()`.
- Count queries: `CountActive<T>()`, `CountInactive<T>()`.
- Optional VContainer integration sample (register + initialize `PoolService`).

## 2.0.0 — Breaking changes (only when needed)

- Store `ClassType` in a rename-safe way (e.g. a type reference with `[MovedFrom]` support or a GUID) instead of an assembly-qualified name string.
- Add pools at runtime (`CreatePool(PoolDatum)`) in addition to the config asset.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-pool`) in sync with every API change.
- Add evaluation prompts for the skill (pool bullets, pooled VFX, VContainer wiring, round reset, debugging "No pool found") and check them on each release.
- Continuous integration running Play Mode tests (e.g. GameCI).
