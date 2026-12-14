# Pool examples

Complete, copy-ready examples (package 1.1.0+). Each one lists the **editor steps** that cannot
be done from code — always pass these on to the user. Namespaces are left out for brevity; put
the classes into the project's namespace.

## Contents
- [1. Bullets with a static bootstrap](#1-bullets-with-a-static-bootstrap)
- [2. Hit VFX that returns itself](#2-hit-vfx-that-returns-itself)
- [3. Pooled plain C# objects](#3-pooled-plain-c-objects)
- [4. Enemy spawner with VContainer](#4-enemy-spawner-with-vcontainer)
- [5. Round reset with SignalBus](#5-round-reset-with-signalbus)
- [6. Floating damage numbers (UI under a Canvas)](#6-floating-damage-numbers-ui-under-a-canvas)
- [7. Tests](#7-tests)

## 1. Bullets with a static bootstrap

Editor steps:
1. *Assets → Create → Pool → PoolConfig* (e.g. `Assets/Settings/PoolConfig.asset`).
2. Bullet prefab: add `Bullet` to the **root**, plus a trigger collider and a kinematic `Rigidbody`.
3. In the config add an element: *Is Mono* ✔, *Mono Prefab* = Bullet prefab, *ClassType* = `Bullet`,
   *Initial Size* 30, *Default Capacity* 30, *Maximum Size* 100.
4. In the first scene: an empty `PoolBootstrap` object with the config assigned.
5. On the player: `Gun`, assign the muzzle transform.

```csharp
// PoolBootstrap.cs
using Pool.Runtime;
using UnityEngine;

[DefaultExecutionOrder(-1000)]
public sealed class PoolBootstrap : MonoBehaviour
{
    #region Fields
    [Header("Pool Bootstrap Fields")]
    [SerializeField] private PoolConfig poolConfig;
    private static bool _isInitialized;
    #endregion

    #region Core
    private void Awake()
    {
        if (_isInitialized)
            return;

        PoolServiceUtilities.Initialize(poolConfig);

        _isInitialized = true;
    }
    #endregion
}
```

```csharp
// Bullet.cs
using Pool.Runtime;
using UnityEngine;

public sealed class Bullet : MonoPoolable
{
    #region Fields
    [Header("Bullet Fields")]
    [SerializeField] private float speed = 25f;
    [SerializeField] private float lifeTime = 2f;
    [SerializeField] private int damage = 10;
    private TrailRenderer _trail;
    private Vector3 _direction;
    private float _remainingTime;
    private bool _isFlying;
    #endregion

    #region Getters
    public int Damage => damage;
    #endregion

    #region Core
    public override void OnCreated() => _trail = GetComponent<TrailRenderer>();
    public override void OnGetFromPool() => _remainingTime = lifeTime;
    public override void OnReturnToPool()
    {
        _isFlying = false;
        _direction = Vector3.zero;
    }
    public override void OnDestroyed() { }
    #endregion

    #region Executes
    public void Launch(Vector3 position, Vector3 direction)
    {
        transform.SetPositionAndRotation(position, Quaternion.LookRotation(direction));

        if (_trail)
            _trail.Clear();   // otherwise the trail streaks from the last position

        _direction = direction.normalized;
        _isFlying = true;
    }
    private void Despawn() => PoolServiceUtilities.ReleaseMono(this);   // T = Bullet
    #endregion

    #region Update
    private void Update()
    {
        if (!_isFlying)
            return;

        transform.position += _direction * (speed * Time.deltaTime);

        _remainingTime -= Time.deltaTime;

        if (_remainingTime <= 0f)
            Despawn();
    }
    #endregion

    #region Receivers
    private void OnTriggerEnter(Collider other)
    {
        if (!_isFlying)
            return;

        if (other.TryGetComponent(out Health health))
            health.TakeDamage(damage);

        Despawn();
    }
    #endregion
}
```

```csharp
// Gun.cs
using Pool.Runtime;
using UnityEngine;

public sealed class Gun : MonoBehaviour
{
    #region Fields
    [Header("Gun Fields")]
    [SerializeField] private Transform muzzle;
    [SerializeField] private float fireInterval = 0.15f;
    private float _cooldown;
    #endregion

    #region Update
    private void Update()
    {
        _cooldown -= Time.deltaTime;

        if (!Input.GetMouseButton(0) || _cooldown > 0f)
            return;

        _cooldown = fireInterval;

        Bullet bullet = PoolServiceUtilities.GetMono<Bullet>();      // was: Instantiate(bulletPrefab)
        bullet.Launch(muzzle.position, muzzle.forward);
    }
    #endregion
}
```

```csharp
// Health.cs (used by the bullet)
using UnityEngine;

public sealed class Health : MonoBehaviour
{
    #region Fields
    [Header("Health Fields")]
    [SerializeField] private int maxHealth = 100;
    private int _current;
    #endregion

    #region Getters
    public int Current => _current;
    #endregion

    #region Core
    private void Awake() => _current = maxHealth;
    #endregion

    #region Executes
    public void TakeDamage(int amount) => _current = Mathf.Max(0, _current - amount);
    public void ResetHealth() => _current = maxHealth;
    #endregion
}
```

Notes:
- `_isFlying` makes `Update`/`OnTriggerEnter` ignore the bullet during pre-warm and after release
  in the same frame (a trigger can fire twice before deactivation — the second release is ignored
  by the pool anyway).
- `Input.GetMouseButton` is the legacy Input Manager; with the Input System package use an
  `InputAction` instead.

## 2. Hit VFX that returns itself

Editor steps:
1. VFX prefab: `ParticleSystem` on the root with *Looping* off, *Play On Awake* off and
   *Stop Action* = **Callback**; add `PooledEffect` to the same object.
2. Config element: *Is Mono* ✔, prefab, *ClassType* = `PooledEffect`, *Initial Size* 10, *Maximum Size* 30.

```csharp
// PooledEffect.cs
using Pool.Runtime;
using UnityEngine;

[RequireComponent(typeof(ParticleSystem))]
public sealed class PooledEffect : MonoPoolable
{
    #region Fields
    private ParticleSystem _particleSystem;
    #endregion

    #region Core
    public override void OnCreated()
    {
        _particleSystem = GetComponent<ParticleSystem>();

        ParticleSystem.MainModule main = _particleSystem.main;
        main.stopAction = ParticleSystemStopAction.Callback;   // safety net if the prefab is not set up
    }
    public override void OnGetFromPool() { }
    public override void OnReturnToPool() =>
        _particleSystem.Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear);
    public override void OnDestroyed() { }
    #endregion

    #region Executes
    public void PlayAt(Vector3 position, Quaternion rotation)
    {
        transform.SetPositionAndRotation(position, rotation);

        _particleSystem.Play(true);   // after GetMono: the object is active now
    }
    #endregion

    #region Receivers
    private void OnParticleSystemStopped() => PoolServiceUtilities.ReleaseMono(this);
    #endregion
}
```

```csharp
// Usage, e.g. in Bullet.OnTriggerEnter before Despawn():
PoolServiceUtilities.GetMono<PooledEffect>().PlayAt(transform.position, Quaternion.LookRotation(-_direction));
```

Why `Play` is in `PlayAt` and not in `OnGetFromPool`: the object is still inactive inside
`OnGetFromPool` (`SetActive(true)` comes after it), and pre-warm calls `OnGetFromPool` too.

## 3. Pooled plain C# objects

Short-lived plain objects (commands, requests, timers) can be pooled with `PurePoolable` to avoid
GC allocations. They are created with `new T()` by reflection — keep a public parameterless
constructor and pass data through a method.

Editor step: config element with *Is Mono* **off**, *ClassType* = `DelayedCall`, *Initial Size* 16,
*Maximum Size* 64.

```csharp
// DelayedCall.cs
using System;
using Pool.Runtime;

public sealed class DelayedCall : PurePoolable
{
    #region Fields
    private Action _callback;
    private float _remainingTime;
    #endregion

    #region Getters
    public bool IsDue => _remainingTime <= 0f;
    #endregion

    #region Core
    public override void OnCreated() { }
    public override void OnGetFromPool() { }
    public override void OnReturnToPool()
    {
        _callback = null;          // don't keep the target alive
        _remainingTime = 0f;
    }
    public override void OnDestroyed() => _callback = null;
    #endregion

    #region Executes
    public void Setup(float delay, Action callback)
    {
        _remainingTime = delay;
        _callback = callback;
    }
    public void Tick(float deltaTime) => _remainingTime -= deltaTime;
    public void Invoke() => _callback?.Invoke();
    #endregion
}
```

```csharp
// DelayedCallScheduler.cs
using System;
using System.Collections.Generic;
using Pool.Runtime;
using UnityEngine;

public sealed class DelayedCallScheduler : MonoBehaviour
{
    #region ReadonlyFields
    private readonly List<DelayedCall> _calls = new();
    #endregion

    #region Executes
    public void Schedule(float delay, Action callback)
    {
        DelayedCall call = PoolServiceUtilities.GetPure<DelayedCall>();
        call.Setup(delay, callback);

        _calls.Add(call);
    }
    #endregion

    #region Update
    private void Update()
    {
        for (int i = _calls.Count - 1; i >= 0; i--)
        {
            DelayedCall call = _calls[i];
            call.Tick(Time.deltaTime);

            if (!call.IsDue)
                continue;

            _calls.RemoveAt(i);
            call.Invoke();

            PoolServiceUtilities.ReleasePure(call);
        }
    }
    #endregion

    #region Core
    private void OnDestroy()
    {
        _calls.ForEach(PoolServiceUtilities.ReleasePure);
        _calls.Clear();
    }
    #endregion
}
```

Note: `_calls.ForEach(PoolServiceUtilities.ReleasePure)` works because the list is typed
`List<DelayedCall>` (T is inferred as `DelayedCall`). A `List<PurePoolable>` would look for a
`PurePoolable` pool → `No pool found`.

## 4. Enemy spawner with VContainer

The project registers `PoolService` in its root/application scope (CoreGameTemplate style) and
**initializes it** with a build callback. Plain classes get `PoolService` injected; the pooled
enemies receive it through `Setup(...)` because pooled prefabs are not injected.

Editor steps:
1. Enemy prefab: `Enemy` + `Health` on the root (plus visuals/colliders). Config element:
   *Is Mono* ✔, prefab, *ClassType* = `Enemy`, *Initial Size* 10, *Maximum Size* 50.
2. Assign the config to the `ApplicationScope` (root scope). Create the `EnemySpawnerSettings`
   asset (*Assets → Create → Game → Enemy Spawner Settings*) and assign it plus the player
   transform to the `GameScope`.

```csharp
// PoolServiceContainerBuilderExtension.cs
using Pool.Runtime;
using VContainer;

public static class PoolServiceContainerBuilderExtension
{
    #region Executes
    public static void RegisterPoolService(this IContainerBuilder containerBuilder, PoolConfig poolConfig)
    {
        containerBuilder.Register<PoolService>(Lifetime.Singleton).WithParameter(poolConfig).AsSelf();

        containerBuilder.RegisterBuildCallback(container => container.Resolve<PoolService>().Initialize());
    }
    #endregion
}
```

```csharp
// ApplicationScope.cs (root scope, e.g. on a DontDestroyOnLoad object / VContainer root)
using Pool.Runtime;
using UnityEngine;
using VContainer;
using VContainer.Unity;

public sealed class ApplicationScope : LifetimeScope
{
    #region Fields
    [Header("Application Scope Fields")]
    [SerializeField] private PoolConfig poolConfig;
    #endregion

    #region Bindings
    protected override void Configure(IContainerBuilder builder) => builder.RegisterPoolService(poolConfig);
    #endregion
}
```

```csharp
// EnemySpawnerSettings.cs
using UnityEngine;

[CreateAssetMenu(fileName = "EnemySpawnerSettings", menuName = "Game/Enemy Spawner Settings")]
public sealed class EnemySpawnerSettings : ScriptableObject
{
    #region Fields
    [Header("Enemy Spawner Settings Fields")]
    [SerializeField, Min(0.1f)] private float spawnInterval = 1.5f;
    [SerializeField, Min(1f)] private float spawnRadius = 12f;
    [SerializeField, Min(1)] private int maxAlive = 20;
    #endregion

    #region Getters
    public float SpawnInterval => spawnInterval;
    public float SpawnRadius => spawnRadius;
    public int MaxAlive => maxAlive;
    #endregion
}
```

```csharp
// Enemy.cs
using System;
using Pool.Runtime;
using UnityEngine;

[RequireComponent(typeof(Health))]
public sealed class Enemy : MonoPoolable
{
    #region Fields
    [Header("Enemy Fields")]
    [SerializeField] private float moveSpeed = 3f;
    private Health _health;
    private PoolService _poolService;
    private Transform _target;
    private Action<Enemy> _onDespawned;
    #endregion

    #region Core
    public override void OnCreated() => _health = GetComponent<Health>();
    public override void OnGetFromPool() => _health.ResetHealth();
    public override void OnReturnToPool()
    {
        _target = null;
        _onDespawned = null;
    }
    public override void OnDestroyed() { }
    #endregion

    #region Executes
    public void Setup(PoolService poolService, Vector3 position, Transform target, Action<Enemy> onDespawned)
    {
        _poolService = poolService;
        _target = target;
        _onDespawned = onDespawned;

        transform.position = position;
    }
    public void Despawn()
    {
        _onDespawned?.Invoke(this);

        _poolService.ReleaseMono(this);
    }
    #endregion

    #region Update
    private void Update()
    {
        if (!_target)
            return;

        if (_health.Current <= 0)
        {
            Despawn();
            return;
        }

        transform.position = Vector3.MoveTowards(transform.position, _target.position, moveSpeed * Time.deltaTime);
    }
    #endregion
}
```

```csharp
// EnemySpawner.cs (plain C# entry point)
using System;
using System.Collections.Generic;
using Pool.Runtime;
using UnityEngine;
using VContainer.Unity;
using Random = UnityEngine.Random;

public sealed class EnemySpawner : ITickable, IDisposable
{
    #region ReadonlyFields
    private readonly PoolService _poolService;
    private readonly EnemySpawnerSettings _settings;
    private readonly Transform _player;
    private readonly List<Enemy> _alive = new();
    #endregion

    #region Fields
    private float _timer;
    #endregion

    #region Constructor
    public EnemySpawner(PoolService poolService, EnemySpawnerSettings settings, Transform player)
    {
        _poolService = poolService;
        _settings = settings;
        _player = player;
    }
    #endregion

    #region Core
    public void Tick()
    {
        _timer -= Time.deltaTime;

        if (_timer > 0f || _alive.Count >= _settings.MaxAlive)
            return;

        _timer = _settings.SpawnInterval;

        Vector2 offset = Random.insideUnitCircle.normalized * _settings.SpawnRadius;
        Vector3 position = _player.position + new Vector3(offset.x, 0f, offset.y);

        Enemy enemy = _poolService.GetMono<Enemy>();
        enemy.Setup(_poolService, position, _player, OnEnemyDespawned);

        _alive.Add(enemy);
    }
    public void Dispose()
    {
        // Scene scope is going away, the pooled enemies (under PoolParent) are not: return them.
        foreach (Enemy enemy in _alive.ToArray())
            enemy.Despawn();
    }
    #endregion

    #region Receivers
    private void OnEnemyDespawned(Enemy enemy) => _alive.Remove(enemy);
    #endregion
}
```

```csharp
// GameScope.cs (scene scope, child of ApplicationScope)
using UnityEngine;
using VContainer;
using VContainer.Unity;

public sealed class GameScope : LifetimeScope
{
    #region Fields
    [Header("Game Scope Fields")]
    [SerializeField] private EnemySpawnerSettings enemySpawnerSettings;
    [SerializeField] private Transform player;
    #endregion

    #region Bindings
    protected override void Configure(IContainerBuilder builder)
    {
        builder.RegisterInstance(enemySpawnerSettings).AsSelf();

        builder.RegisterEntryPoint<EnemySpawner>().WithParameter(player).AsSelf();
    }
    #endregion
}
```

Notes:
- Without the `RegisterBuildCallback`, `GetMono<Enemy>()` throws `No pool found for type Enemy.`
  (the dictionaries are only filled by `Initialize()`).
- `EnemySpawner` and the enemies use the injected instance; never mix in `PoolServiceUtilities`.

## 5. Round reset with SignalBus

On game over / restart, every bullet, enemy and effect that is still out must go back to the pool
— they live under the `DontDestroyOnLoad` `PoolParent` and survive scene reloads otherwise.
Uses the SignalBus package (`SignalBus.Runtime`; the type is written `SignalBus.Runtime.SignalBus`
because the namespace and class share the name). The signal must be declared once (e.g.
`builder.DeclareSignal<GameOverSignal>()` in the scope, CoreGameTemplate style).

```csharp
// GameSignals.cs
public readonly struct GameOverSignal
{
    #region Properities
    public bool IsSuccess { get; }
    #endregion

    #region Constructor
    public GameOverSignal(bool isSuccess) => IsSuccess = isSuccess;
    #endregion
}
```

```csharp
// PoolCleanupHandler.cs — registered with builder.RegisterEntryPoint<PoolCleanupHandler>().AsSelf();
using System;
using Pool.Runtime;
using VContainer.Unity;

public sealed class PoolCleanupHandler : IInitializable, IDisposable
{
    #region ReadonlyFields
    private readonly SignalBus.Runtime.SignalBus _signalBus;
    private readonly PoolService _poolService;
    #endregion

    #region Constructor
    public PoolCleanupHandler(SignalBus.Runtime.SignalBus signalBus, PoolService poolService)
    {
        _signalBus = signalBus;
        _poolService = poolService;
    }
    #endregion

    #region Core
    public void Initialize() => _signalBus.Subscribe<GameOverSignal>(OnGameOverSignal);
    public void Dispose()
    {
        _signalBus.Unsubscribe<GameOverSignal>(OnGameOverSignal);

        ReleaseAll();
    }
    #endregion

    #region SignalReceivers
    private void OnGameOverSignal(GameOverSignal signal) => ReleaseAll();
    #endregion

    #region Executes
    private void ReleaseAll()
    {
        _poolService.ReleaseAllMono<Bullet>();
        _poolService.ReleaseAllMono<PooledEffect>();
        _poolService.ReleaseAllMono<Enemy>();
    }
    #endregion
}
```

Caveats:
- `ReleaseAll…` does not notify your gameplay lists. In example 4 the spawner's `_alive` list
  would keep released enemies — call `enemy.Despawn()` through the spawner instead, or clear its
  list on the same signal.
- Want the memory back (e.g. leaving a level with unique enemies)? `ReleaseAllMono<T>()` **then**
  `DestroyAllMono<T>()`. The pool is not pre-warmed again; the next `Get` instantiates.

## 6. Floating damage numbers (UI under a Canvas)

Pooled objects are created under `PoolParent`, which is not a Canvas. UI must be re-parented after
`Get` and parented back in `OnReturnToPool` — otherwise the scene's Canvas destroys it on unload.

Editor steps: damage-number prefab = `RectTransform` with a `TextMeshProUGUI`, `CanvasGroup` and
`DamageNumber` on the root. Config element: *Is Mono* ✔, prefab, *ClassType* = `DamageNumber`,
*Initial Size* 10, *Maximum Size* 40. Put `DamageNumberSpawner` on the HUD Canvas and assign the camera.

```csharp
// DamageNumber.cs
using Pool.Runtime;
using TMPro;
using UnityEngine;

[RequireComponent(typeof(CanvasGroup))]
public sealed class DamageNumber : MonoPoolable
{
    #region Fields
    [Header("Damage Number Fields")]
    [SerializeField] private TMP_Text text;
    [SerializeField] private float duration = 0.8f;
    [SerializeField] private float riseSpeed = 80f;
    private CanvasGroup _canvasGroup;
    private Transform _poolParent;
    private float _elapsed;
    #endregion

    #region Core
    public override void OnCreated()
    {
        _canvasGroup = GetComponent<CanvasGroup>();
        _poolParent = transform.parent;        // the PoolParent
    }
    public override void OnGetFromPool()
    {
        _elapsed = 0f;
        _canvasGroup.alpha = 1f;
    }
    public override void OnReturnToPool() => transform.SetParent(_poolParent, false);
    public override void OnDestroyed() { }
    #endregion

    #region Executes
    public void Show(RectTransform canvas, Vector2 anchoredPosition, int amount)
    {
        transform.SetParent(canvas, false);
        ((RectTransform)transform).anchoredPosition = anchoredPosition;

        text.SetText("{0}", amount);
    }
    #endregion

    #region Update
    private void Update()
    {
        _elapsed += Time.deltaTime;

        ((RectTransform)transform).anchoredPosition += Vector2.up * (riseSpeed * Time.deltaTime);
        _canvasGroup.alpha = 1f - _elapsed / duration;

        if (_elapsed >= duration)
            PoolServiceUtilities.ReleaseMono(this);
    }
    #endregion
}
```

```csharp
// DamageNumberSpawner.cs
using Pool.Runtime;
using UnityEngine;

[RequireComponent(typeof(RectTransform))]
public sealed class DamageNumberSpawner : MonoBehaviour
{
    #region Fields
    [Header("Damage Number Spawner Fields")]
    [SerializeField] private Camera worldCamera;
    private RectTransform _canvasRect;
    #endregion

    #region Core
    private void Awake() => _canvasRect = (RectTransform)transform;
    private void OnDestroy() => PoolServiceUtilities.ReleaseAllMono<DamageNumber>();   // before the Canvas dies
    #endregion

    #region Executes
    public void Spawn(Vector3 worldPosition, int amount)
    {
        Vector2 screenPoint = worldCamera.WorldToScreenPoint(worldPosition);

        RectTransformUtility.ScreenPointToLocalPointInRectangle(_canvasRect, screenPoint, null,
            out Vector2 localPoint);   // null camera: Screen Space - Overlay canvas

        PoolServiceUtilities.GetMono<DamageNumber>().Show(_canvasRect, localPoint, amount);
    }
    #endregion
}
```

Note: `anchoredPosition` equals the local point only when the prefab's anchors are centred
(the default for a new UI element).

## 7. Tests

Play Mode tests (the service calls `DontDestroyOnLoad`). A new `PoolService` per test keeps tests
independent from the static utilities and from each other.

```csharp
using System.Collections;
using NUnit.Framework;
using Pool.Runtime;
using UnityEngine;
using UnityEngine.TestTools;

public sealed class PoolServiceTests
{
    private sealed class TestMonoPoolable : MonoPoolable
    {
        public int CreatedCount, GetCount, ReturnCount, DestroyedCount;
        public override void OnCreated() => CreatedCount++;
        public override void OnGetFromPool() => GetCount++;
        public override void OnReturnToPool() => ReturnCount++;
        public override void OnDestroyed() => DestroyedCount++;
    }

    private sealed class TestPurePoolable : PurePoolable
    {
        public int CreatedCount, GetCount, ReturnCount, DestroyedCount;
        public override void OnCreated() => CreatedCount++;
        public override void OnGetFromPool() => GetCount++;
        public override void OnReturnToPool() => ReturnCount++;
        public override void OnDestroyed() => DestroyedCount++;
    }

    private GameObject _prefab;
    private PoolConfig _config;
    private PoolService _poolService;

    [SetUp]
    public void SetUp()
    {
        _prefab = new GameObject("TestPrefab");
        _prefab.AddComponent<TestMonoPoolable>();

        _config = ScriptableObject.CreateInstance<PoolConfig>();
        _config.PoolData = new[]
        {
            new PoolDatum
            {
                IsMono = true, MonoPrefab = _prefab, ClassType = typeof(TestMonoPoolable),
                InitialSize = 2, DefaultCapacity = 2, MaximumSize = 3
            },
            new PoolDatum
            {
                IsMono = false, ClassType = typeof(TestPurePoolable),
                InitialSize = 0, DefaultCapacity = 0, MaximumSize = 1
            }
        };

        _poolService = new PoolService(_config);
        _poolService.Initialize();
    }

    [TearDown]
    public void TearDown()
    {
        GameObject poolParent;
        while ((poolParent = GameObject.Find("PoolParent")) != null)
            Object.DestroyImmediate(poolParent);

        Object.DestroyImmediate(_prefab);
        Object.DestroyImmediate(_config);
    }

    [Test]
    public void Get_Reuses_Prewarmed_Instance_And_Activates_It()
    {
        TestMonoPoolable obj = _poolService.GetMono<TestMonoPoolable>();

        Assert.AreEqual(1, obj.CreatedCount);
        Assert.AreEqual(2, obj.GetCount);          // pre-warm get + this get
        Assert.IsTrue(obj.gameObject.activeSelf);
        Assert.AreEqual("PoolParent", obj.transform.parent.name);
    }

    [Test]
    public void Release_Deactivates_And_Second_Release_Is_Ignored()
    {
        TestMonoPoolable obj = _poolService.GetMono<TestMonoPoolable>();

        _poolService.ReleaseMono(obj);
        _poolService.ReleaseMono(obj);

        Assert.IsFalse(obj.gameObject.activeSelf);
        Assert.AreEqual(2, obj.ReturnCount);       // pre-warm release + one real release
    }

    [Test]
    public void Release_Over_MaximumSize_Destroys_Object()
    {
        TestPurePoolable first = _poolService.GetPure<TestPurePoolable>();
        TestPurePoolable second = _poolService.GetPure<TestPurePoolable>();

        _poolService.ReleasePure(first);
        _poolService.ReleasePure(second);          // MaximumSize = 1 → destroyed

        Assert.AreEqual(0, first.DestroyedCount);
        Assert.AreEqual(1, second.DestroyedCount);
        Assert.AreSame(first, _poolService.GetPure<TestPurePoolable>());
    }

    [UnityTest]
    public IEnumerator ReleaseAll_Then_DestroyAll_Destroys_Everything()
    {
        TestMonoPoolable a = _poolService.GetMono<TestMonoPoolable>();
        TestMonoPoolable b = _poolService.GetMono<TestMonoPoolable>();

        _poolService.ReleaseAllMono<TestMonoPoolable>();
        _poolService.DestroyAllMono<TestMonoPoolable>();

        yield return null;                         // Object.Destroy happens at the end of the frame

        Assert.IsTrue(a == null);
        Assert.IsTrue(b == null);
    }

    [Test]
    public void Unknown_Type_Throws() =>
        Assert.Throws<System.InvalidOperationException>(() => _poolService.GetPure<UnregisteredPoolable>());

    private sealed class UnregisteredPoolable : PurePoolable
    {
        public override void OnCreated() { }
        public override void OnGetFromPool() { }
        public override void OnReturnToPool() { }
        public override void OnDestroyed() { }
    }
}
```

Test asmdef (`Tests/PlayMode/MyGame.Tests.PlayMode.asmdef`):
```json
{
    "name": "MyGame.Tests.PlayMode",
    "references": ["Pool.Runtime", "MyGame.Runtime", "UnityEngine.TestRunner", "UnityEditor.TestRunner"],
    "overrideReferences": true,
    "precompiledReferences": ["nunit.framework.dll"],
    "autoReferenced": false,
    "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```
