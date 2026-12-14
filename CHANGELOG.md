## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-pool`): teaches AI assistants how to write poolable classes, fill the `PoolConfig`, initialize the service (statically or with VContainer), replace `Instantiate`/`Destroy` with get/release, reset pooled objects correctly and troubleshoot common problems
  - `SKILL.md`: rules, lifecycle and callback order, workflow, quick reference and troubleshooting table
  - `references/api.md`: every type and member, pool sizes, exact error messages, scenes and `DontDestroyOnLoad`, VContainer wiring, IL2CPP stripping, extending without editing the package, testing
  - `references/examples.md`: complete examples (bullets with a static bootstrap, self-returning VFX, pooled plain C# objects, VContainer enemy spawner, round reset with SignalBus, UI damage numbers, tests)
  - `templates/`: starting points for a `MonoPoolable`, a `PurePoolable`, a static bootstrap and a VContainer registration extension
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- `PoolConfig.asset` referenced a missing script GUID, so the sample config showed "The associated script can not be loaded"
- README: `ReleaseAllMono`/`ReleaseAllPure`/`DestroyAllMono`/`DestroyAllPure` were shown with an object argument; they take only a type argument (`ReleaseAllMono<T>()`)
- README: removed the claims that pools are created automatically when needed and that releasing an object of the wrong type logs an error; pools come from the `PoolConfig` and an unknown type throws `InvalidOperationException`
- `.unitypackage`: test assembly definitions now reference the Runtime assembly shipped in the package (in 1.0.0 they pointed to a missing GUID, so the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-01-29

### Added
- Core pooling system architecture with PoolBase abstract class.
- IPoolable interface with lifecycle methods (OnCreated, OnGetFromPool, OnReturnToPool, OnDestroyed).
- MonoPool implementation for Unity MonoBehaviour objects.
- PurePool implementation for non-MonoBehaviour C# classes.
- MonoPoolable and PurePoolable abstract classes for easy implementation.
- PoolService for centralized pool management.
- PoolServiceUtilities with static helper methods for easy access.
- PoolConfig ScriptableObject for configuration management.
- PoolDatum structure for individual pool configuration.
- Custom PoolDatumDrawer for improved editor experience.
- Comprehensive PlayMode tests for all pooling functionality.
- Test cases for MonoPool and PurePool lifecycle methods.
- README with comprehensive documentation and usage examples.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A