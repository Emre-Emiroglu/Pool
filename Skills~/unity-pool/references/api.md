# Pool API reference

Package: `com.emreemiroglu.pool` · Assembly: `Pool.Runtime` (auto-referenced, no package
dependencies; uses `UnityEngine.Pool.ObjectPool<T>`) · Namespace: `Pool.Runtime`.

## Contents
- [IPoolable](#ipoolable)
- [MonoPoolable and PurePoolable](#monopoolable-and-purepoolable)
- [PoolConfig](#poolconfig)
- [PoolDatum](#pooldatum)
- [PoolService](#poolservice)
- [PoolServiceUtilities](#poolserviceutilities)
- [MonoPool, PurePool and PoolBase](#monopool-purepool-and-poolbase)
- [Lifecycle and callback order](#lifecycle-and-callback-order)
- [Sizes: InitialSize, DefaultCapacity, MaximumSize](#sizes-initialsize-defaultcapacity-maximumsize)
- [Get, Release, Destroy and the "all" variants in detail](#get-release-destroy-and-the-all-variants-in-detail)
- [Errors and exceptions](#errors-and-exceptions)
- [Scenes, DontDestroyOnLoad and the PoolParent](#scenes-dontdestroyonload-and-the-poolparent)
- [Wiring: static (no DI)](#wiring-static-no-di)
- [Wiring: VContainer](#wiring-vcontainer)
- [IL2CPP and code stripping](#il2cpp-and-code-stripping)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## IPoolable

```csharp
public interface IPoolable
{
    void OnCreated();       // once, right after the instance is created
    void OnGetFromPool();   // every Get (also right after OnCreated)
    void OnReturnToPool();  // every Release
    void OnDestroyed();     // when the pool destroys the instance
}
```

Implement it directly on a `MonoBehaviour` (pooled prefab component) or on a plain class, or
derive from the abstract helpers below. The pool calls the methods; your code normally doesn't.

## MonoPoolable and PurePoolable

```csharp
public abstract class MonoPoolable : MonoBehaviour, IPoolable { /* 4 × public abstract void On…() */ }
public abstract class PurePoolable : IPoolable { /* 4 × public abstract void On…() */ }
```

- Both only declare the four callbacks as `abstract` — every subclass must override all four
  (empty bodies are fine).
- No Unity messages in `MonoPoolable`; subclasses may use `Awake`, `OnEnable`, `Update`, … freely.
- `PurePoolable` subclasses are created with `Activator.CreateInstance<T>()`: they need a
  **public parameterless constructor** (the implicit one is enough) and cannot receive constructor
  arguments. Private nested classes work (their implicit constructor is public).
- The *ClassType* popup in the `PoolDatum` drawer lists every non-abstract class that implements
  `IPoolable` in all loaded assemblies (Mono and pure mixed, test classes included), shown by
  short name (`Type.Name`) — two classes with the same name in different namespaces look identical.

## PoolConfig

`[CreateAssetMenu(fileName = "PoolConfig", menuName = "Pool/PoolConfig")] public sealed class PoolConfig : ScriptableObject`

| Member | Behaviour |
|---|---|
| `PoolDatum[] PoolData { get; set; }` | The pools to create. Serialized as `poolData`. Setter exists so configs can be built in code/tests. |

- Create: *Assets → Create → Pool → PoolConfig*. The `PoolConfig.asset` that ships inside the
  package is an empty sample in a read-only folder — use your own.
- Code: `PoolConfig config = ScriptableObject.CreateInstance<PoolConfig>(); config.PoolData = new[] { … };`
  (`PoolData` is `null` until assigned → `Initialize` throws `NullReferenceException`).
- Several configs are possible, but one `PoolService` uses exactly one config.

## PoolDatum

`[Serializable] public struct PoolDatum` — one pool. All properties have getters **and** setters.

| Property (serialized field) | Default | Meaning / rules |
|---|---|---|
| `bool IsMono` (`isMono`) | `false` | `true` → `MonoPool<T>` (prefab instances), `false` → `PurePool<T>` (`new T()`). |
| `GameObject MonoPrefab` (`monoPrefab`) | `null` | Prefab instantiated for Mono pools. Its **root** must have the `ClassType` component (`GetComponent<T>()`). Ignored for pure pools; the Inspector hides it when *Is Mono* is off. |
| `Type ClassType` (`classTypeName`) | `null` | The pooled type and the pool's key. Stored as `Type.AssemblyQualifiedName`; read with `Type.GetType(...)` → `null` if the class was renamed, moved to another namespace/assembly, or nothing was picked. Setting `null` stores `null`. |
| `int InitialSize` (`initialSize`) | `0` | Objects pre-created during `Initialize` (actually kept: `min(InitialSize, MaximumSize)`). |
| `int DefaultCapacity` (`defaultCapacity`) | `0` | Initial capacity of `ObjectPool`'s internal list only; does **not** create objects. 0 is fine. |
| `int MaximumSize` (`maximumSize`) | `0` | Max number of **idle** objects kept. Must be ≥ 1, otherwise `ObjectPool`'s constructor throws. |

Inspector (custom `PoolDatumDrawer`): *Is Mono*, *Mono Prefab* (only when Is Mono), a
*ClassType* popup, *Initial Size*, *Default Capacity*, *Maximum Size*. The popup shows index 0
when the stored name is empty or unknown, but **writes nothing until the selection changes** (or
*Is Mono* / *Mono Prefab* is changed) — verify by picking the type explicitly. A newly written
class appears in the popup only after Unity recompiles (the type list is cached per drawer instance;
reselect the asset if it is missing).

Code (e.g. tests, runtime-built configs):
```csharp
new PoolDatum
{
    IsMono = true, MonoPrefab = bulletPrefab, ClassType = typeof(Bullet),
    InitialSize = 20, DefaultCapacity = 20, MaximumSize = 100
};
```

## PoolService

`public sealed class PoolService` — plain C# class (not a `MonoBehaviour`, no Unity callbacks).

| Member | Behaviour |
|---|---|
| `PoolService(PoolConfig config)` | Stores the config. Creates nothing. |
| `void Initialize()` | Creates a new `GameObject("PoolParent")`, calls `Object.DontDestroyOnLoad` on it, then for each `PoolDatum` creates `MonoPool<ClassType>(datum, parent)` or `PurePool<ClassType>(datum)` by reflection and stores it in a dictionary keyed by `ClassType` (Mono and pure in separate dictionaries; a duplicate key overwrites). Each pool pre-warms in its constructor. No guard: a second call creates a second parent and new pools; the old ones are orphaned. |
| `T GetMono<T>() where T : MonoBehaviour, IPoolable` | Gets from the Mono pool keyed `typeof(T)`. |
| `T GetPure<T>() where T : class, IPoolable` | Gets from the pure pool keyed `typeof(T)`. |
| `void ReleaseMono<T>(T obj)` / `void ReleasePure<T>(T obj)` | Returns `obj` to the pool keyed `typeof(T)`. |
| `void DestroyMono<T>(T obj)` / `void DestroyPure<T>(T obj)` | Destroys `obj` through the pool (see details below). |
| `void ReleaseAllMono<T>()` / `void ReleaseAllPure<T>()` | Releases every object of that pool that is currently out (got and not released). |
| `void DestroyAllMono<T>()` / `void DestroyAllPure<T>()` | Destroys all **idle** objects of that pool and forgets the active ones. |

- Every method looks the pool up by `typeof(T)` (the compile-time generic argument), never by
  `obj.GetType()`. Unknown key → `InvalidOperationException("No pool found for type {typeof(T)}.")`.
- There is no `Dispose`, no count/"is active" query, no API to add a pool after `Initialize`, and
  no access to the `PoolParent` transform.
- Single public constructor → VContainer can construct it (`WithParameter(config)` or a registered
  `PoolConfig` instance).

## PoolServiceUtilities

`public static class PoolServiceUtilities` — a global `PoolService`.

| Member | Behaviour |
|---|---|
| `static void Initialize(PoolConfig poolConfig)` | `new PoolService(poolConfig)` + `Initialize()`. Calling it again replaces the service (old pools/objects orphaned under the old `PoolParent`). |
| `GetMono`, `GetPure`, `ReleaseMono`, `ReleasePure`, `DestroyMono`, `DestroyPure`, `ReleaseAllMono`, `ReleaseAllPure`, `DestroyAllMono`, `DestroyAllPure` | Same signatures and behaviour as `PoolService`, forwarded to the static instance. Before `Initialize` → `NullReferenceException`. |
| `static void ThrowNoPoolFoundException<T>() where T : IPoolable` | Throws `InvalidOperationException("No pool found for type {typeof(T)}.")` (used by `PoolService`). |
| `static void LogNoPoolFoundError<T>() where T : IPoolable` | `Debug.LogError("No pool found for type {typeof(T)}.")`. Not used by the package itself. |

The static service and any DI-registered `PoolService` are **different instances with different
pools**. Pick one per project.

## MonoPool, PurePool and PoolBase

```csharp
public abstract class PoolBase<T> where T : class, IPoolable
public sealed class MonoPool<T> : PoolBase<T> where T : MonoBehaviour, IPoolable   // ctor (PoolDatum, Transform parent)
public sealed class PurePool<T> : PoolBase<T> where T : class, IPoolable           // ctor (PoolDatum)
```

- `PoolBase` wraps `new ObjectPool<T>(CreateObject, GetFromPool, ReturnToPool, DestroyObject,
  collectionCheck: true, poolDatum.DefaultCapacity, poolDatum.MaximumSize)` and tracks active and
  released objects in two `HashSet<T>`s.
- `Get`, `Release`, `Destroy`, `ReleaseAll`, `DestroyAll` are **`internal`** — you can construct a
  `MonoPool<T>`/`PurePool<T>` but can't use it from outside the package. Use `PoolService`.
- `MonoPool`: create = `Object.Instantiate(MonoPrefab, parent).GetComponent<T>()` then `OnCreated()`;
  get = `OnGetFromPool()` then `gameObject.SetActive(true)`; release = `OnReturnToPool()` then
  `SetActive(false)`; destroy = `OnDestroyed()` then `Object.Destroy(gameObject)` (end of frame).
- `PurePool`: create = `Activator.CreateInstance<T>()` then `OnCreated()`; get/release/destroy only
  call the callback (destroyed pure objects are simply dropped for the GC).

## Lifecycle and callback order

```
Initialize()
  └─ per datum: create pool ─► pre-warm InitialSize times:
        Get: create (Instantiate/new) ─► OnCreated ─► OnGetFromPool ─► SetActive(true)*
     then release all of them:
        OnReturnToPool ─► SetActive(false)*   (beyond MaximumSize: OnDestroyed ─► Object.Destroy*)

GetMono<T>() / GetPure<T>()
  ├─ pool has idle object: take the last released one (LIFO)
  └─ empty: create ─► OnCreated
  ─► OnGetFromPool ─► SetActive(true)*  ─► (Unity: OnEnable; Start on first activation)

ReleaseMono(obj) / ReleasePure(obj)
  ─► already released? → ignored
  ─► OnReturnToPool ─► SetActive(false)* ─► (Unity: OnDisable)
  ─► idle count < MaximumSize ? keep : OnDestroyed ─► Object.Destroy*

* Mono pools only
```

Consequences:
- `OnGetFromPool` cannot rely on `OnEnable` having run, and the object is still inactive there
  (`StartCoroutine` fails). Put "activate" logic in `OnEnable` or after `GetMono` returns.
- `Awake` runs inside `Instantiate` (before `OnCreated`) when the prefab is active; when the prefab
  is saved inactive, `Awake` runs at the first `SetActive(true)` — after `OnCreated` and
  `OnGetFromPool`. Keep prefabs active, or don't depend on `Awake` in `OnCreated`.
- Pre-warming runs `OnGetFromPool`/`OnReturnToPool` once per pre-created object during
  `Initialize()`, plus `OnEnable`/`OnDisable` and any *Play On Awake* audio/particles.
- `OnCreated` is the place for one-time caching (`GetComponent`, allocating lists).

## Sizes: InitialSize, DefaultCapacity, MaximumSize

| Situation | Result |
|---|---|
| `MaximumSize` = 0 (default) or negative | `Initialize()` throws (see [Errors](#errors-and-exceptions)). |
| `InitialSize` = 0 | Nothing pre-created; first `Get` instantiates. |
| `InitialSize` > `MaximumSize` | `InitialSize` objects are created, then all but `MaximumSize` are destroyed again during warm-up. |
| More `Get`s than idle objects | New objects are created — there is **no upper limit on active objects**. |
| Release while `MaximumSize` objects are idle | The released object is destroyed (`OnReturnToPool`, then `OnDestroyed`). |

Rule of thumb: `InitialSize` = typical simultaneous count, `MaximumSize` = peak simultaneous count
(≥ `InitialSize`), `DefaultCapacity` = `InitialSize` or 0.

## Get, Release, Destroy and the "all" variants in detail

- **Get** always returns an object (created if needed), marks it active and not released.
  Objects are not moved, re-parented or reset by the package.
- **Release** ignores objects already released through the pool (no exception, no callback).
  It does **not** check that the object came from this pool: releasing a manually instantiated
  `T` adopts it (deactivated, but it stays under its current parent).
- **Destroy(obj)** removes `obj` from both tracking sets and calls `OnDestroyed` (+
  `Object.Destroy` for Mono). Safe for objects you currently hold. For a **released** object the
  instance stays in Unity's `ObjectPool` list: a later `Get` returns the destroyed object
  (Mono: `MissingReferenceException`; pure: `OnGetFromPool` on an "destroyed" object), and releasing
  it again throws `InvalidOperationException: Trying to release an object that has already been
  released to the pool.` Destroy idle objects only with `DestroyAll…`.
- **ReleaseAll** releases a snapshot of the active objects (safe to call while iterating gameplay
  lists of them; objects destroyed outside the pool throw `MissingReferenceException` here).
- **DestroyAll** clears both tracking sets and calls `ObjectPool.Clear()`, which destroys only the
  **idle** objects. Active objects are not destroyed and are no longer tracked (a later
  `ReleaseAll` won't see them; releasing one manually still works and puts it back into the pool).
  The pool stays usable; it is **not** pre-warmed again. To clear a pool completely:
  `ReleaseAll…<T>()` then `DestroyAll…<T>()`.

## Errors and exceptions

| Exception / message | Thrown by | Cause |
|---|---|---|
| `InvalidOperationException: No pool found for type {T}.` | any Get/Release/Destroy | No pool for exactly `typeof(T)` in the Mono (resp. pure) dictionary. |
| `NullReferenceException` | `PoolServiceUtilities.*` | `Initialize` not called yet. |
| `NullReferenceException` | `PoolService.Initialize` | `config` or `config.PoolData` is `null`. |
| `ArgumentNullException` (from `Type.MakeGenericType`) | `Initialize` | `ClassType` resolves to `null`. |
| `ArgumentException: GenericArguments[0], '…', on 'Pool.Runtime.MonoPool`1[T]' violates the constraint of type 'T'.` | `Initialize` | *Is Mono* on a non-`MonoBehaviour` type. |
| `TargetInvocationException` (inner: `ArgumentException: Max Size must be greater than 0`) | `Initialize` | `MaximumSize` ≤ 0. Pools are constructed via `Activator.CreateInstance`, so constructor exceptions are wrapped — read `InnerException`. |
| `TargetInvocationException` (inner: `ArgumentException` / `NullReferenceException` / `MissingComponentException`) | `Initialize` | Pre-warm failed: no `MonoPrefab` ("The Object you want to instantiate is null."), prefab root without the `ClassType` component, or your `OnCreated`/`OnGetFromPool` threw. Without pre-warm (`InitialSize` 0) the same errors come unwrapped from the first `GetMono`. |
| `MissingMethodException` | `Initialize` / `GetPure` | Pure type without public parameterless constructor (or stripped in IL2CPP). |
| `InvalidOperationException` (DontDestroyOnLoad … only in play mode) | `Initialize` | Called in Edit Mode. |
| `MissingReferenceException` | Get/Release/ReleaseAll | Pooled object destroyed outside the pool. |
| `InvalidOperationException: Trying to release an object that has already been released to the pool.` | Release | Releasing an object after `DestroyMono/Pure` was called on it while it was idle. |
| Warning "You are trying to create a MonoBehaviour using the 'new' keyword" | `Initialize` / `GetPure` | `MonoBehaviour` type configured as pure (*Is Mono* off). |

## Scenes, DontDestroyOnLoad and the PoolParent

- `Initialize()` creates one root `GameObject` named `PoolParent` and marks it
  `DontDestroyOnLoad`; all Mono instances are its children and **survive scene loads**, including
  active ones. Release (or `ReleaseAll…`) gameplay objects when leaving a scene.
- Initialize once per application (bootstrap scene, root/application `LifetimeScope`). A
  `PoolService` registered in a scene scope is re-created per scene load and leaks a `PoolParent`
  each time.
- Don't re-parent pooled objects into scene hierarchies (they get destroyed with the scene). If
  you must (e.g. UI under a Canvas), re-parent back to the old parent in `OnReturnToPool` — save
  `transform.parent` in `OnCreated` — and release before the scene unloads.
- UI prefabs under `PoolParent` are not under a Canvas: re-parent them to a Canvas after `Get`
  (`transform.SetParent(canvasTransform, false)`) and back in `OnReturnToPool`.
- No API removes the `PoolParent`; to tear everything down (tests, "return to title" that re-creates
  services) release/destroy all pools and `Object.Destroy(GameObject.Find("PoolParent"))`.

## Wiring: static (no DI)

```csharp
public sealed class PoolBootstrap : MonoBehaviour
{
    [SerializeField] private PoolConfig poolConfig;
    private void Awake() => PoolServiceUtilities.Initialize(poolConfig);
}
```
- Must run before any spawner's `Awake`/`Start`: put it in a bootstrap scene, or give it a
  negative *Script Execution Order* / `[DefaultExecutionOrder(-1000)]`.
- Guard against double initialization if the bootstrap object can be loaded twice (static flag or
  `DontDestroyOnLoad` singleton) — see `templates/PoolBootstrap.cs.txt`.

## Wiring: VContainer

Real-world registration (CoreGameTemplate `ApplicationScope`):
```csharp
public static void RegisterPoolService(this IContainerBuilder containerBuilder, PoolConfig poolConfig) =>
    containerBuilder.Register<PoolService>(Lifetime.Singleton).WithParameter(poolConfig).AsSelf();
```
This alone **never calls `Initialize()`** (PoolService implements no VContainer entry-point
interface), so every `GetMono` would throw `No pool found`. Initialize it once the container is built:
```csharp
public static void RegisterPoolService(this IContainerBuilder containerBuilder, PoolConfig poolConfig)
{
    containerBuilder.Register<PoolService>(Lifetime.Singleton).WithParameter(poolConfig).AsSelf();
    containerBuilder.RegisterBuildCallback(container => container.Resolve<PoolService>().Initialize());
}
```
- Register it in the root/application scope (`Lifetime.Singleton`) so child scenes share it.
- Consumers get `PoolService` injected (constructor for plain classes/entry points,
  `[Inject] public void Construct(PoolService poolService)` for `MonoBehaviour`s registered with
  `RegisterComponentInHierarchy<T>()` / `RegisterComponent(instance)`).
- Pooled objects themselves are **not** injected (`Object.Instantiate`, not
  `IObjectResolver.Instantiate`). Give them what they need after `Get` (a `Launch(…)`/`Setup(…)`
  method taking the `PoolService` or a release callback).

## IL2CPP and code stripping

Pools are created with `Type.MakeGenericType` + `Activator.CreateInstance`, and pure objects with
`Activator.CreateInstance<T>()`. Generic instances over reference types share code in IL2CPP, so this
works in player builds; but with a high *Managed Stripping Level* constructors that are only reached
by reflection can be stripped (`MissingMethodException` in the player, not in the Editor). Fix with
a `link.xml` in `Assets/`:
```xml
<linker>
  <assembly fullname="Pool.Runtime" preserve="all"/>
  <assembly fullname="Assembly-CSharp">
    <type fullname="MyGame.MoveCommand" preserve="all"/>
  </assembly>
</linker>
```
or `[UnityEngine.Scripting.Preserve]` on the pure poolable's constructor.

## Extending without editing the package

Spawn helpers as extension methods in the project:
```csharp
public static class PoolServiceExtensions
{
    public static T GetMono<T>(this PoolService poolService, Vector3 position, Quaternion rotation)
        where T : MonoBehaviour, IPoolable
    {
        T obj = poolService.GetMono<T>();
        obj.transform.SetPositionAndRotation(position, rotation);
        return obj;
    }
}
```
Other ideas (all project-side): a counting wrapper service (track active objects per type), a
`MonoPoolable` subclass with an auto-release timer, an `IPoolable` base that stores and restores
its original parent. Keep subclasses `abstract` only when they are meant to be inherited; remember
that pools are keyed by the concrete type.

## Testing

- Play Mode only (`[UnityTest]` / `[Test]` in a Play Mode assembly): `Initialize` uses
  `DontDestroyOnLoad`.
- Build the config in code (`ScriptableObject.CreateInstance<PoolConfig>()`, `PoolDatum` setters).
  A prefab can be a runtime `GameObject` with the component added — like the package's own tests.
- Prefer a `new PoolService(config)` per test over the static utilities to keep tests independent.
- `[TearDown]`: `Object.Destroy(GameObject.Find("PoolParent"))` (one per `Initialize`; loop until
  none is left), destroy the runtime prefab and `Object.Destroy` the config.
- `Object.Destroy` is deferred: `yield return null` before asserting that a Mono object is gone.
- Test asmdef: references `Pool.Runtime`, the project's runtime asmdef, `UnityEngine.TestRunner`,
  `UnityEditor.TestRunner`; `overrideReferences: true` with `nunit.framework.dll`;
  `defineConstraints: ["UNITY_INCLUDE_TESTS"]`.
