# Templates

Starting points for pooled objects and for wiring the Pool package. Replace the placeholders,
rename each file to `{ClassName}.cs` (e.g. `MonoPoolable.cs.txt` → `Bullet.cs`), and move it to
the project's folder and namespace.

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's namespace (match neighbouring files) | `MyGame.Runtime` |
| `__NAME__` | Class name of the pooled object, PascalCase | `Bullet`, `DelayedCall` |

| File | Becomes | Notes |
|---|---|---|
| `MonoPoolable.cs.txt` | `{Name} : MonoPoolable` | Pooled prefab component (bullet, enemy, VFX); goes on the prefab **root** |
| `PurePoolable.cs.txt` | `{Name} : PurePoolable` | Pooled plain C# object; keep the public parameterless constructor |
| `PoolBootstrap.cs.txt` | `PoolBootstrap` (`MonoBehaviour`) | Wiring **without** DI: initializes `PoolServiceUtilities` once |
| `PoolServiceContainerBuilderExtension.cs.txt` | `PoolServiceContainerBuilderExtension` | Wiring **with** VContainer: registers **and initializes** `PoolService` |

Use either `PoolBootstrap` or the VContainer extension, never both (two independent sets of pools).
If the project already has a `RegisterPoolService` extension without the `RegisterBuildCallback`
line, add that line instead of creating a second extension.

Remember to tell the user the editor steps: add the component to the prefab root, add a
`PoolDatum` to the `PoolConfig` (*Is Mono*, *Mono Prefab*, *ClassType*, sizes with
*Maximum Size* ≥ 1) and assign the config to the bootstrap/scope.
