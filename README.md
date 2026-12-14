# Pool
Pool is a modular object pool system designed for Unity. It manages pools for both MonoBehaviour and pure C# classes, optimizing performance by eliminating unnecessary object creation and destruction.

## Features
Pool offers a flexible and efficient object pooling solution:
* Object Pool Management: Creates and manages separate pools for MonoBehaviour and pure C# classes.
* Config-Driven Pool Management: Pools are declared in a `PoolConfig` asset and created together when the service is initialized; objects are retrieved and released by type.
* Performance Optimization: Reduces the overhead of frequent object instantiations and destruction by reusing objects.
* Customizable Pool Configurations: Configure the initial size, default capacity, and maximum size of each pool.
* AI Agent Skill: A Claude skill (`Skills~/unity-pool`) that teaches AI coding assistants how to pool objects with the package (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/Pool.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/Pool.git#Pool-1.1.0`.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/Pool.git
```
This project is developed using Unity version 6000.2.6f2.

## Usage
* Initializing the PoolService:
    ```csharp
    PoolConfig config = ...;  // ScriptableObject: Assets > Create > Pool > PoolConfig
    PoolServiceUtilities.Initialize(config);
    ```
  Every pooled type needs an entry in the config (`ClassType`, `Is Mono` + `Mono Prefab` for MonoBehaviours, `Initial Size`, `Default Capacity`, `Maximum Size` of at least 1). Initialize once, before any object is requested.
  
* Getting an Object from the Pool:
    ```csharp
    MyMonoObject monoObj = PoolServiceUtilities.GetMono<MyMonoObject>();
    MyPureObject pureObj = PoolServiceUtilities.GetPure<MyPureObject>();
    ```
  
* Releasing an Object to the Pool:
    ```csharp
    PoolServiceUtilities.ReleaseMono(objMono);
    PoolServiceUtilities.ReleasePure(objPure);
    PoolServiceUtilities.ReleaseAllMono<MyMonoObject>();
    PoolServiceUtilities.ReleaseAllPure<MyPureObject>();
    ```
  
* Destroying an Object:
    ```csharp
    PoolServiceUtilities.DestroyMono(objMono);
    PoolServiceUtilities.DestroyPure(objPure);
    PoolServiceUtilities.DestroyAllMono<MyMonoObject>();  // destroys the released (idle) objects; call ReleaseAllMono first to destroy all
    PoolServiceUtilities.DestroyAllPure<MyPureObject>();
    ```
* Error Handling:
  * Pool Wasn't Found: If you get, release or destroy an object of a type that has no entry in the `PoolConfig`, an `InvalidOperationException` ("No pool found for type ...") is thrown. Pools are looked up by the exact generic type, so releasing an object through a base-class variable also throws this exception.
  * Service Not Initialized: Calling `PoolServiceUtilities` methods before `PoolServiceUtilities.Initialize` throws a `NullReferenceException`.

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-pool/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to write poolable classes,
fill the `PoolConfig`, initialize the service (statically or with VContainer), replace `Instantiate`/`Destroy` with
get/release, reset pooled objects correctly and troubleshoot common problems.
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, lifecycle and callback order, workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, pool sizes, error messages, scenes and `DontDestroyOnLoad`, VContainer wiring, IL2CPP stripping
- `references/examples.md` – complete examples (bullets, self-returning VFX, pooled plain C# objects, VContainer enemy spawner, round reset with SignalBus, UI damage numbers, tests)
- `templates/` – starting points for a `MonoPoolable`, a `PurePoolable`, a static bootstrap and a VContainer registration extension

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.pool/Skills~/unity-pool .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.pool@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-pool` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-pool` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Pool the bullets of my gun"*, *"Make the hit particles return to the pool when they finish"*,
*"Register the pool service in my VContainer ApplicationScope"* or *"Why do I get 'No pool found for type Enemy'?"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.
