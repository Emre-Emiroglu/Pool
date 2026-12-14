---
name: unity-pool
description: Pool, reuse and spawn objects in a Unity project that uses the Pool package (com.emreemiroglu.pool), a config-driven object pool for MonoBehaviour prefabs and plain C# classes built on UnityEngine.Pool.ObjectPool. Use whenever the user wants to pool bullets, projectiles, enemies, pickups, VFX/particles, damage numbers, audio sources or plain C# objects (commands, timers, requests), replace Instantiate/Destroy with get/release, make a poolable class, fill a PoolConfig asset, pre-warm a pool, return everything to the pool on game over/restart, register PoolService in VContainer (LifetimeScope) or use the static PoolServiceUtilities, or write tests for pooled objects. Also use when debugging "No pool found for type ...", InvalidOperationException, NullReferenceException from PoolServiceUtilities, ArgumentNullException / ArgumentException / TargetInvocationException / "Max Size must be greater than 0" during Initialize, "violates the constraint of type 'T'", MissingReferenceException or MissingMethodException on pooled objects, objects that keep old state, never come back, appear at the wrong position, are destroyed instead of reused, or survive scene loads under "PoolParent", and when the code references IPoolable, MonoPoolable, PurePoolable, PoolService, PoolServiceUtilities, PoolConfig, PoolDatum, MonoPool, PurePool, PoolBase, OnCreated, OnGetFromPool, OnReturnToPool, OnDestroyed or the Pool.Runtime namespace.
---

# Unity Pool

Pool (`com.emreemiroglu.pool`, Unity 6000.2+) is a small object pool in one namespace,
`Pool.Runtime`. Pools are **declared in a `PoolConfig` asset** (one `PoolDatum` per pooled
type), created all at once by `PoolService.Initialize()`, and used by **type**:
`GetMono<Bullet>()`, `ReleaseMono(bullet)`. Internally each pool wraps Unity's
`UnityEngine.Pool.ObjectPool<T>`.

| Type | Kind | Role |
|---|---|---|
| `IPoolable` | interface | Four lifecycle callbacks: `OnCreated`, `OnGetFromPool`, `OnReturnToPool`, `OnDestroyed` |
| `MonoPoolable` | abstract `MonoBehaviour, IPoolable` | Base for pooled prefab components (bullets, enemies, VFX) |
| `PurePoolable` | abstract class, `IPoolable` | Base for pooled plain C# objects (needs a public parameterless constructor) |
| `PoolConfig` | `ScriptableObject` (*Assets → Create → Pool → PoolConfig*) | `PoolDatum[] PoolData` — the list of pools |
| `PoolDatum` | serializable struct | `IsMono`, `MonoPrefab`, `ClassType`, `InitialSize`, `DefaultCapacity`, `MaximumSize` |
| `PoolService` | plain C# class | Creates the pools from a config; `Get/Release/Destroy(All)Mono/Pure<T>` |
| `PoolServiceUtilities` | static class | Global `PoolService` wrapper: `Initialize(config)` + the same methods |
| `MonoPool<T>`, `PurePool<T>`, `PoolBase<T>` | pool classes | Internal machinery; their `Get`/`Release` are `internal` — always go through `PoolService` |

```
PoolConfig asset ──► PoolService.Initialize() ──► one pool per PoolDatum (keyed by ClassType)
                                                    │  pre-warms InitialSize objects
GetMono<T>() / GetPure<T>() ◄───────────────────────┤  OnCreated → OnGetFromPool (→ SetActive(true))
ReleaseMono(obj) / ReleasePure(obj) ───────────────►│  OnReturnToPool (→ SetActive(false))
DestroyMono(obj) / DestroyAll…<T>() ───────────────►│  OnDestroyed (→ Object.Destroy)
```

Your job with this skill: write the poolable class in the package's style, add (or tell the user
to add) its `PoolDatum` to the `PoolConfig`, make sure the service is initialized exactly once,
replace `Instantiate`/`Destroy` with get/release, reset state correctly, and list the editor steps.

## Hard rules

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.pool` in `Packages/manifest.json` (or
     `Packages/packages-lock.json`), or for `Assets/Pool/` when imported as a `.unitypackage`.
     If missing, tell the user to add it via *Package Manager → Add package from git URL* →
     `https://github.com/Emre-Emiroglu/Pool.git`.
   - Assembly `Pool.Runtime` is auto-referenced, so `Assembly-CSharp` sees it. Code in its **own
     asmdef** must list `"Pool.Runtime"` in `references` (GUID references are fine too), otherwise
     `CS0246: The type or namespace name 'Pool' could not be found`.
   - Add `using Pool.Runtime;`. If the project has its own type or namespace named `Pool`, write
     `global::Pool.Runtime`.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/`. The
   `PoolConfig.asset` inside the package is an empty sample — create the project's own config
   asset. Missing feature (spawn at position, counts, auto-return) → project-side extension
   methods or a wrapper service (see `references/api.md#extending-without-editing-the-package`).
3. **Every pooled type needs a `PoolDatum` in the config, and the service must be initialized
   once before use.** There is no auto-creation: an unknown type throws
   `InvalidOperationException: No pool found for type X.` Calling `PoolServiceUtilities` before
   `Initialize` throws `NullReferenceException`. `PoolService` is **not** self-initializing:
   with VContainer, `Register<PoolService>` alone never calls `Initialize()` — add
   `RegisterBuildCallback(c => c.Resolve<PoolService>().Initialize())` (see
   `templates/PoolServiceContainerBuilderExtension.cs.txt`). Initializing twice creates a second,
   independent set of pools and a second `PoolParent`; the old objects are never cleaned up.
4. **`PoolDatum` must be valid or `Initialize()` throws.**
   - `MaximumSize` must be **≥ 1** (default is 0!) → otherwise `TargetInvocationException` wrapping
     `ArgumentException: Max Size must be greater than 0`.
   - `ClassType` must resolve. It is stored as an assembly-qualified **string**; renaming the class,
     changing its namespace or moving it to another assembly breaks it (→ `ArgumentNullException`).
     In the Inspector the *ClassType* popup shows the first type even when nothing is stored — pick
     the type explicitly (choose another one and back if it is already shown).
   - `IsMono = true` needs a `MonoBehaviour` type (else `ArgumentException … violates the
     constraint of type 'T'`) **and** a `MonoPrefab` whose **root** has that component. A
     `MonoBehaviour` type with `IsMono = false` creates broken objects with `new` (Unity warns
     "You are trying to create a MonoBehaviour using the 'new' keyword").
   - One datum per type (a duplicate `ClassType` silently replaces the earlier pool).
5. **Pools are keyed by the exact generic type.** `GetMono<Enemy>()` does not find a pool
   registered for `Goblin : Enemy`. `ReleaseMono(obj)` infers `T` from the **static** type of
   `obj`: releasing a `Goblin` through an `Enemy` variable (or `this` inside a non-sealed base class)
   looks for the `Enemy` pool → `No pool found`. Release with the concrete type
   (`ReleaseMono((Goblin)enemy)`, or `ReleaseMono(this)` inside the sealed concrete class).
6. **Reset state in the callbacks — and know their order.**
   - `OnCreated` runs once per instance (after `Instantiate`/`new`). `OnGetFromPool` runs on
     **every** get, **including right after creation**. `OnReturnToPool` on every release.
   - Mono: `OnGetFromPool` runs **before** `SetActive(true)` (object still inactive: no
     `StartCoroutine`, `OnEnable` comes after) and `OnReturnToPool` **before** `SetActive(false)`.
   - Pre-warm (`InitialSize`) gets and releases each object once during `Initialize()`, so
     `OnGetFromPool`/`OnReturnToPool`, `OnEnable`/`OnDisable` and `Play On Awake` effects run then.
   - Clear velocities, timers, events, trails, tweens, target references in `OnReturnToPool` (or at
     the start of `OnGetFromPool`); never assume a fresh object.
7. **Position and parent are not managed.** Mono objects are instantiated under a
   `DontDestroyOnLoad` object named `PoolParent` and stay there; `GetMono` does not move them.
   Set position/rotation right after getting (then `TrailRenderer.Clear()` / reset physics).
   If you re-parent a pooled object into a scene, it is destroyed with that scene while the pool
   still references it → `MissingReferenceException` later.
8. **Release, don't destroy — and never touch the pool from `OnDisable`/`OnDestroy`.** Don't call
   `Destroy`/`SetActive(false)` on pooled objects yourself. Each object is released by exactly one
   owner (double release is ignored). Releasing during the object's own deactivation (e.g. in
   `OnDisable`) calls `SetActive(false)` while Unity is already deactivating it — release from
   gameplay code (hit, lifetime over, `OnParticleSystemStopped`) instead.
9. **`DestroyMono`/`DestroyPure` only on objects you currently hold (got and not released).**
   Destroying a *released* object leaves it inside Unity's pool; a later `Get` returns the destroyed
   object (`MissingReferenceException` for Mono). `DestroyAll…<T>()` destroys only the **released**
   objects and forgets the active ones — call `ReleaseAll…<T>()` first to destroy everything.
10. **`MaximumSize` caps the idle objects, not the total.** `Get` always creates a new object when
    the pool is empty; releasing while `MaximumSize` objects are already idle **destroys** the
    released object (`OnReturnToPool` then `OnDestroyed`). `DefaultCapacity` only pre-sizes the
    internal list. Effective pre-warm = `min(InitialSize, MaximumSize)`.
11. **Pooled objects are not injected.** Prefabs are created with `Object.Instantiate` and pure
    objects with `Activator.CreateInstance<T>()` — VContainer `[Inject]` never runs and pure
    poolables can't have constructor parameters. Pass dependencies after `Get` (e.g.
    `bullet.Launch(direction, owner)`), or let the object call the static `PoolServiceUtilities`.
    Don't mix: objects from a DI `PoolService` can't be released through `PoolServiceUtilities`.
12. **Follow the package's code style** in code you write next to it: `sealed` classes,
    `#region Fields / ReadonlyFields / Getters / Constructor / Core / Executes / Receivers` blocks,
    `[SerializeField] private` camelCase fields exposed through getters, `_camelCase` private fields,
    XML `<summary>` docs, expression bodies for one-liners — unless the project clearly uses another style.

## Workflow: pooling a new object

1. **Explore.** Find how the project creates the service: `grep -rn "PoolServiceUtilities.Initialize\|PoolService" Assets`
   (static bootstrap vs. VContainer `RegisterPoolService` / `Register<PoolService>`), the existing
   `PoolConfig` asset(s) (`grep -rl "poolData:" Assets --include=*.asset`) and existing poolables
   (`grep -rn ": MonoPoolable\|: PurePoolable\|IPoolable" Assets`). Check that the service really
   gets `Initialize()`d.
2. **Write the poolable** from `templates/MonoPoolable.cs.txt` or `templates/PurePoolable.cs.txt`
   (placeholders in `templates/README.md`). Never overwrite existing files.
3. **Replace creation/destruction**: `Instantiate(prefab)` → `GetMono<T>()` + set position/data;
   `Destroy(gameObject)` → `ReleaseMono(this)` (or the spawner releases it).
4. **Wire the service** if nothing does yet: `templates/PoolBootstrap.cs.txt` (static, no DI) or
   `templates/PoolServiceContainerBuilderExtension.cs.txt` (VContainer, root/application scope).
5. **Finish with the editor steps** for the user: add the component to the prefab root; in the
   `PoolConfig` add an element → *Is Mono* (for prefabs), *Mono Prefab*, *ClassType* (pick the new
   class — it appears only after Unity has compiled it), *Initial Size*, *Default Capacity*,
   *Maximum Size* ≥ 1; assign the config to the bootstrap/scope.

Full examples (bullets, VFX auto-return, pure pooled objects, VContainer, round reset with
SignalBus, a spawn-at-position extension, tests): `references/examples.md`.
Exact API, defaults and edge cases: `references/api.md`.

## Quick reference

```csharp
using Pool.Runtime;
using UnityEngine;

public sealed class Bullet : MonoPoolable
{
    [SerializeField] private float speed = 20f;
    [SerializeField] private float lifeTime = 2f;
    private Vector3 _direction;
    private float _timer;

    public void Launch(Vector3 position, Vector3 direction)
    {
        transform.SetPositionAndRotation(position, Quaternion.LookRotation(direction));
        _direction = direction;
    }
    public override void OnCreated() { }
    public override void OnGetFromPool() => _timer = lifeTime;
    public override void OnReturnToPool() => _direction = Vector3.zero;
    public override void OnDestroyed() { }

    private void Update()
    {
        transform.position += _direction * (speed * Time.deltaTime);
        if ((_timer -= Time.deltaTime) <= 0f)
            PoolServiceUtilities.ReleaseMono(this);       // T = Bullet (sealed, static type)
    }
}

// Bootstrap (once, before anything spawns):  PoolServiceUtilities.Initialize(poolConfig);
// Spawn:   PoolServiceUtilities.GetMono<Bullet>().Launch(muzzle.position, muzzle.forward);
// Pure:    var cmd = PoolServiceUtilities.GetPure<MoveCommand>(); … PoolServiceUtilities.ReleasePure(cmd);
// Reset:   PoolServiceUtilities.ReleaseAllMono<Bullet>();
// Destroy: PoolServiceUtilities.ReleaseAllMono<Bullet>(); PoolServiceUtilities.DestroyAllMono<Bullet>();
// DI:      inject PoolService and call the same instance methods (poolService.GetMono<Bullet>()).
```

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| `InvalidOperationException: No pool found for type X.` | No `PoolDatum` with that `ClassType` (or with the other `IsMono` value: Mono and pure pools are separate); generic type is a base class/interface instead of the concrete type; `ReleaseMono(this)` in a base class; the service used is not the one initialized with the config. |
| `NullReferenceException` in `PoolServiceUtilities.GetMono/…` | `PoolServiceUtilities.Initialize(config)` never ran (or runs later — use `Awake` + Script Execution Order / a bootstrap scene), or the project uses a DI `PoolService` instead. |
| `NullReferenceException` in `PoolService.Initialize` | Config not assigned, or `PoolData` is null (config created with `CreateInstance` and never filled). |
| `TargetInvocationException` → `ArgumentException: Max Size must be greater than 0` | A `PoolDatum` has `MaximumSize` 0 (the default). Set ≥ 1. |
| `ArgumentNullException` in `Initialize` (`MakeGenericType`) | `ClassType` empty or no longer resolvable (class renamed/moved). Re-select it in the config. |
| `ArgumentException: … violates the constraint of type 'T'` | *Is Mono* checked for a non-`MonoBehaviour` class. |
| "You are trying to create a MonoBehaviour using the 'new' keyword" | *Is Mono* unchecked for a `MonoBehaviour` class. |
| `TargetInvocationException` → `ArgumentException` / `NullReferenceException` / `MissingComponentException` in `MonoPool.CreateObject` | `MonoPrefab` missing, or its root has no component of `ClassType` (component on a child). |
| `MissingMethodException` for a pure type | No public parameterless constructor; in IL2CPP builds it may be stripped — add `[UnityEngine.Scripting.Preserve]` to the constructor or a `link.xml`. |
| `MissingReferenceException` on get/release | The pooled object was destroyed outside the pool (scene unload after re-parenting, manual `Destroy`, `DestroyMono` on a released object). |
| Object appears at the old position / with a trail streak | `GetMono` doesn't move objects; set the transform after getting, then `TrailRenderer.Clear()`. |
| Object keeps old state (health, velocity, target) | Reset in `OnReturnToPool`/`OnGetFromPool`; `OnCreated` runs only once. |
| `OnEnable`/particles/sounds fire at startup | Pre-warm gets and releases `InitialSize` objects during `Initialize`. Gate effects in `OnGetFromPool`, or disable *Play On Awake*. |
| `StartCoroutine` error "game object … is inactive" in `OnGetFromPool` | The object is activated after `OnGetFromPool`; start coroutines in `OnEnable` or after `GetMono` returns. |
| Released objects get destroyed / `OnDestroyed` runs on release | More than `MaximumSize` objects are idle; raise `MaximumSize`. |
| `DestroyAll…` leaves objects in the scene | It destroys only released objects; call `ReleaseAll…` first. |
| Objects survive scene loads / duplicated `PoolParent` | `PoolParent` is `DontDestroyOnLoad`; initialize once (root scope / bootstrap scene), release all on scene exit. |
| `[Inject]` fields null on a pooled prefab | Pool uses `Object.Instantiate`; pass dependencies after `Get`. |
| `InvalidOperationException` "DontDestroyOnLoad can only be used in play mode" | `Initialize` called in Edit Mode (editor script, Edit Mode test). Pools work only in Play Mode. |
| `CS0311` / `CS0452` on `GetMono<T>` / `GetPure<T>` | `GetMono` needs `MonoBehaviour, IPoolable`; `GetPure` needs a `class` implementing `IPoolable`. |
| `CS0246 'Pool' could not be found` | Project asmdef doesn't reference `Pool.Runtime`. |

## Tests

Pool tests are **Play Mode** tests (`[UnityTest]`): `PoolService.Initialize()` always calls
`DontDestroyOnLoad` on the `PoolParent`, which throws `InvalidOperationException` in Edit Mode —
even for pure-only configs. Pure poolable *classes* themselves can be unit-tested in Edit Mode by
calling their callbacks directly. Build the config
in code: `ScriptableObject.CreateInstance<PoolConfig>()` and `PoolData = new[] { new PoolDatum { … } }`
(the setters exist for this). Test asmdefs reference `Pool.Runtime` (plus `UnityEngine.TestRunner`,
`UnityEditor.TestRunner`, `nunit.framework.dll`). Destroy the `PoolParent` GameObject and the prefab
in `[TearDown]`, otherwise every test leaves a `DontDestroyOnLoad` object behind. See
`references/examples.md#7-tests`.
