# Unity & Unreal Engine Skills Pack

Total bundled skills: **15**


## Index

- **`unity-animation`** (awesome-gamedev-agent-skills-main): Unity 6.7 and 6.3 LTS character animation with the Animator (Mecanim): states and transitions, blend trees, Avatar Mask layers, root motion and humanoid IK. Use for SetTrigger wiri...
- **`unity-build-pipeline`** (awesome-gamedev-agent-skills-main): Builds and ships Unity 6.7 and 6.3 LTS players: Build Profiles, IL2CPP vs Mono, managed stripping with link.xml, scripted BuildPlayer, Addressables and CI or headless builds. Use w...
- **`unity-build-size`** (awesome-gamedev-agent-skills-main): Finds and shrinks what makes a Unity 6.7 or 6.3 LTS build too big: Build Report reading, uncompressed textures, glTFast models, PCM audio and per-platform levers. Use when an APK, ...
- **`unity-csharp-scripting`** (awesome-gamedev-agent-skills-main): Writes and fixes Unity 6.7 and 6.3 LTS C# gameplay scripts. Use for MonoBehaviour lifecycle, per-frame allocations and GC spikes, serialized fields, missing scripts, .meta/GUID iss...
- **`unity-input-system`** (awesome-gamedev-agent-skills-main): Wires Unity 6.7 and 6.3 LTS player input with the Input System package: .inputactions assets, action maps, PlayerInput and control schemes. Use when input does nothing or fires und...
- **`unity-navmesh`** (awesome-gamedev-agent-skills-main): Unity 6.7 and 6.3 LTS pathfinding with the AI Navigation package: NavMeshSurface baking, NavMeshAgent, NavMeshLink jumps and runtime rebakes. Use when a Unity enemy should chase or...
- **`unity-physics`** (awesome-gamedev-agent-skills-main): Unity 6.7 and 6.3 LTS dynamic bodies in 3D and 2D. Use when an enemy or object falls through the floor, OnTriggerEnter never fires or a ground ray hits the player, and for Rigidbod...
- **`unity-scriptableobjects`** (awesome-gamedev-agent-skills-main): Unity 6.7 and 6.3 LTS data and decoupling with ScriptableObjects: CreateAssetMenu config assets, shared runtime variables, event channels and .asset files made from code. Use for r...
- **`unity-tilemap-2d`** (awesome-gamedev-agent-skills-main): Unity 6.7 and 6.3 LTS 2D tilemaps. Use for the Tile Palette, Rule Tiles, runtime SetTile, hex and isometric grids and TilemapCollider2D issues including gaps, characters falling th...
- **`unreal-behavior-trees`** (awesome-gamedev-agent-skills-main): Unreal Engine 5 NPC AI with Behavior Trees, Blackboards, EQS and StateTree: decorators with Observer Aborts, C++ BTTask nodes and running trees from an AIController. Use for UE ene...
- **`unreal-blueprints`** (awesome-gamedev-agent-skills-main): Unreal Engine 5 Blueprint visual scripting: Blueprint Classes vs the Level Blueprint, Event Graph, and Cast, Interfaces and Event Dispatchers. Use for BP graphs, how one Blueprint ...
- **`unreal-cpp-gameplay`** (awesome-gamedev-agent-skills-main): Unreal Engine 5 C++ gameplay code: UCLASS and UPROPERTY reflection, the Gameplay Framework, GC-safe pointers, Build.cs and command-line builds. Use for GENERATED_BODY, Live Coding,...
- **`unreal-enhanced-input`** (awesome-gamedev-agent-skills-main): Unreal Engine 5 player input with Enhanced Input: Input Actions (IA_), Mapping Contexts (IMC_), ETriggerEvent bindings and remappable keys. Use when wiring move, look or fire, buil...
- **`unreal-niagara`** (awesome-gamedev-agent-skills-main): Unreal Engine 5 Niagara VFX: systems, emitters, User parameters, spawning from C++ or Blueprints, bounds and GPU vs CPU sim. Use for any Unreal particle effect, NS_ assets, muzzle ...
- **`unreal-packaging`** (awesome-gamedev-agent-skills-main): Packages and ships Unreal Engine 5 projects: Shipping builds, cooking, pak/IoStore and RunUAT BuildCookRun with UAT and cook log reading. Use for a packaged game with a black scree...


## Skill: `unity-animation`
*Source: awesome-gamedev-agent-skills-main*

# Unity Animation (Animator / Mecanim)

Control animation state with the `Animator` and Animator Controllers in Unity 6.7 LTS
(6000.7) and 6.3 LTS (6000.3): parameters, transitions, blend trees, layers and humanoid IK. A `.controller` file is
text YAML, so you can read its parameters and states without the Editor, and build one from
editor code instead of the Animator window.

## When to use

- Connecting clips into a state machine, driving it from script, blending locomotion
  (idle, walk, run), layering an upper-body action over movement, foot or hand IK.
- The project has `*.controller` and `*.anim` assets, or a rigged model with an Avatar.

**When not to use:** simple value tweens (UI fades, position lerps) → a coroutine in
`unity-csharp-scripting`; when an NPC should attack or flee → `game-ai`; Timeline cutscenes
have no skill here. 2D sprite frame animation uses the same Animator with sprite keyframes.

## Workflow

1. **Read the controller before writing code.** In the `.controller` YAML,
   `m_AnimatorParameters` lists each parameter's `m_Name` and `m_Type` (1 Float, 3 Int,
   4 Bool, 9 Trigger), and each `AnimatorState` document has its `m_Name`. Your script's
   strings must match these exactly.
2. **Set the rig.** Humanoid IK and retargeting need the model imported as Humanoid
   (`animationType: 3` in the model's `.meta`); ask before changing a model's rig, since it
   rebuilds the Avatar.
3. **Drive locomotion with parameters** (`SetFloat`, `SetBool`, `SetInteger`, `SetTrigger`)
   through cached `Animator.StringToHash` ids, and let transitions resolve. Use
   `CrossFadeInFixedTime` only for deliberate scripted cuts such as hit reactions.
4. **Blend continuous motion with a blend tree** driven by one `Float` (or two for 2D
   directional) instead of many states and transitions.
5. **Layer upper-body actions** with an Avatar Mask and `SetLayerWeight`.
6. **Create or change controllers from code** when the Editor UI is not available
   (pattern 3), then re-read the YAML to confirm.
7. **Verify** with the checks below.

## Patterns

### 1. Parameters from script with cached hashes

```csharp
using UnityEngine;

[RequireComponent(typeof(Animator))]
public class CharacterAnim : MonoBehaviour
{
    private static readonly int Speed = Animator.StringToHash("Speed");
    private static readonly int IsGrounded = Animator.StringToHash("IsGrounded");
    private static readonly int Jump = Animator.StringToHash("Jump");
    private Animator _anim;

    private void Awake() => _anim = GetComponent<Animator>();

    public void Tick(float planarSpeed, bool grounded)
    {
        _anim.SetFloat(Speed, planarSpeed, 0.1f, Time.deltaTime);  // damped: no snapping
        _anim.SetBool(IsGrounded, grounded);
    }

    public void DoJump() => _anim.SetTrigger(Jump);   // consumed by the next matching transition
}
```

### 2. Wait for the state you just triggered

```csharp
private System.Collections.IEnumerator AfterAttack()
{
    yield return null;   // let the Animator start the transition
    // During a transition the current state is the one being left; read the next one.
    AnimatorStateInfo info = _anim.IsInTransition(0)
        ? _anim.GetNextAnimatorStateInfo(0)
        : _anim.GetCurrentAnimatorStateInfo(0);
    yield return new WaitForSeconds(info.length);   // approximate inside blend trees
}
```

### 3. Build a controller from editor code

Put this in an `Editor` folder. Run it from a menu item, from the Unity CLI with
`unity command script eval --code 'BuildLocomotionController.Build();'`, or in batch mode with
`-executeMethod BuildLocomotionController.Build`.

```csharp
using UnityEditor;
using UnityEditor.Animations;
using UnityEngine;

public static class BuildLocomotionController
{
    [MenuItem("Tools/Build Locomotion Controller")]
    public static void Build()
    {
        if (!AssetDatabase.IsValidFolder("Assets/Animation"))
            AssetDatabase.CreateFolder("Assets", "Animation");

        var controller = AnimatorController.CreateAnimatorControllerAtPath("Assets/Animation/Player.controller");
        controller.AddParameter("Speed", AnimatorControllerParameterType.Float);
        controller.AddParameter("Jump", AnimatorControllerParameterType.Trigger);

        AnimatorStateMachine sm = controller.layers[0].stateMachine;
        AnimatorState locomotion = sm.AddState("Locomotion");   // assign a clip or blend tree as its motion
        AnimatorState jump = sm.AddState("Jump");
        sm.defaultState = locomotion;

        AnimatorStateTransition toJump = locomotion.AddTransition(jump);
        toJump.hasExitTime = false;   // react to the trigger at once
        toJump.duration = 0.1f;
        toJump.AddCondition(AnimatorConditionMode.If, 0f, "Jump");

        AnimatorStateTransition back = jump.AddTransition(locomotion);
        back.hasExitTime = true;      // return when the jump clip nearly ends
        back.exitTime = 0.9f;

        AssetDatabase.SaveAssets();
    }
}
```

## Verify

- **No Editor needed:** grep the `.controller` for `m_AnimatorParameters` and the state
  names, and compare them with every string or `StringToHash` argument in the scripts. A typo
  does nothing at runtime, so this catches the most common bug for free.
- **Unity CLI with a ready Editor:** `unity command animation.animator get_controller` reads a
  controller's full structure (find its flags with `--help`). In Play mode, read live state:
  `unity command script eval --code 'var a = GameObject.Find("Player").GetComponent<Animator>(); return a.GetCurrentAnimatorStateInfo(0).IsName("Locomotion") + " speed=" + a.GetFloat("Speed");'`
- **No CLI:** a PlayMode test can instantiate the character prefab, set a parameter, wait a
  few frames and assert `GetCurrentAnimatorStateInfo(0).IsName(...)`; see
  `unity-csharp-scripting` for the test setup.
- **Visual quality.** Capture the transition at ordinary speed and frame by frame.
  Record which transition fired. For sliding, measure a planted foot's world displacement
  between contact and lift. Separate state entry from any remaining visual check.

## Gotchas

- **A trigger fires late or "sticks".** A trigger stays set until a transition consumes it.
  If none can consume it now, it fires later at a surprising moment. `ResetTrigger` when the
  moment passes, or use a `Bool` for sustained states.
- **Misspelled parameter names do nothing.** No exception is thrown. Cache hashes and compare
  against the controller YAML (Verify).
- **Transition feels laggy.** `Has Exit Time` waits for the clip to reach its exit time.
  Turn it off for condition-driven transitions (jump, hit).
- **Character slides or will not move.** `Apply Root Motion` is on while code also moves the
  Transform, or the other way round. Choose root motion or scripted movement per character.
- **Upper-body layer overrides the whole body.** Assign an Avatar Mask, pick Override or
  Additive, and set the layer weight.
- **`CrossFade` takes far longer than expected.** Its duration is normalized to the state's
  length. `CrossFadeInFixedTime` takes seconds.
- **IK does nothing.** IK only applies inside `OnAnimatorIK`, needs IK Pass on the layer, and
  needs a Humanoid Avatar.
- **A re-enabled character restarts its animation.** Deactivating the GameObject resets
  its Animator; on re-enable it starts again in the default state with default parameters.
  Set `animator.keepAnimatorStateOnDisable = true` when that is not wanted, or reset the
  parameters yourself when you take the object from the pool.

## References

- Read `references/blend-trees-and-ik.md` when setting up 1D or 2D blend trees, layers with
  Avatar Masks, humanoid IK (`OnAnimatorIK`, look-at, foot IK), or additive reference poses.

## Related skills

- `unity-csharp-scripting`: the MonoBehaviour and coroutine timing used above, and tests.
- `unity-physics`: moving the body that the animation shows.
- `game-ai`: deciding when to play which state.

## Version notes

Last verified: 2026-11-11, against Unity 6000.3.28f1. On 2026-12-16 the same APIs and values
were checked again in the 6000.7.0f1 C# reference source and are unchanged. No Unity Editor
was run.

- `AnimatorControllerParameterType` values (Float 1, Int 3, Bool 4, Trigger 9) and the editor
  API in pattern 3 (`CreateAnimatorControllerAtPath`, `AddParameter`, `AddState`,
  `AddTransition`, `AddCondition`, `hasExitTime`, `exitTime`, `duration`), the model `.meta`
  `animationType` values (Human is 3) and `Animator.keepAnimatorStateOnDisable` were checked in the
  Unity C# reference source at tags 6000.3.28f1 and 6000.7.0f1 (`Modules/Animation/ScriptBindings/`,
  `Editor/Mono/Animation/`, `Editor/Mono/StateMachine.bindings.cs`).
- `animation.animator get_controller` is a `com.unity.pipeline` command, checked against
  1.0.1: https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html
- Manual: https://docs.unity.com/en-us/engine/6000.3/manual and Scripting API `Animator`.


## Skill: `unity-build-pipeline`
*Source: awesome-gamedev-agent-skills-main*

# Unity Build Pipeline

Configure, script, and automate Unity player builds: scenes, platform target, scripting
backend, stripping, and headless/CI builds. Targets **Unity 6.7 LTS (6000.7)** for new
projects and **Unity 6.3 LTS (6000.3)** for existing ones.

## When to use

- Use when setting up Build Settings/Profiles, choosing a platform and scripting backend
  (Mono vs IL2CPP), reducing build size with managed stripping, scripting a repeatable build
  with `BuildPipeline.BuildPlayer`, or wiring a CI/headless build.
- Use when the project has `ProjectSettings/EditorBuildSettings.asset` or a CI build script.

**When *not* to use:** authoring a CI service config end-to-end is DevOps; this skill covers
the Unity-side build API and settings. Console/platform certification specifics are
platform-NDA territory. Storefront submission → `steam-publish` / `itch-publish`. A build, APK
or Web build that is too large (assets, compression, per-platform size settings) →
`unity-build-size`, which sends stripping work back here.

## Core workflow

1. **List the scenes to build** (File → Build Profiles → Scene List, or
   `EditorBuildSettings.scenes`). Only listed, enabled scenes ship; scene 0 is the start scene.
   A Build Profile asset can carry its own Scene List (Add Settings → Scene List); when it
   does, that profile builds its list, not the global one.
2. **Pick the platform target** and switch the active build target if needed
   (`BuildTarget` / `EditorUserBuildSettings`). In batch mode, pass `-buildTarget <name>` on
   the command line instead: `SwitchActiveBuildTarget` is not available there.
3. **Choose the scripting backend** (Player Settings): **Mono** (fast iteration, desktop) vs
   **IL2CPP** (AOT C++; required for many platforms, better perf, harder to reverse). IL2CPP
   needs the platform's C++ toolchain installed. (Forward note: Unity is developing a
   **CoreCLR** backend as a modern .NET runtime successor to Mono, but in Unity 6.7 LTS it is
   still *experimental*, limited to Windows, macOS and Linux, and documented as not suitable
   for production, so on 6.7 and 6.3 the choice stays Mono vs IL2CPP.)
4. **Tune size/perf:** set Managed Stripping Level (Disabled, Mono only → Minimal, the IL2CPP
   default → Medium → High; Unity 6.3 and 6.7 mark Low for future deprecation, so skip it) and
   protect reflection-only code with a `link.xml`. Set Quality Settings per platform.
5. **Script the build** with `BuildPipeline.BuildPlayer(BuildPlayerOptions)` and **inspect the
   returned `BuildReport`** — a non-`Succeeded` result must fail your pipeline.
6. **Run headless** for CI with `-batchmode -quit -executeMethod`, and check the exit code.
7. **Verify** the actual output runs (launch the player), not just that the build returned
   without throwing.

## Patterns

### 1. Scripted build with a result check

```csharp
using UnityEditor;
using UnityEditor.Build.Reporting;
using UnityEngine;

public static class BuildScript
{
    [MenuItem("Build/Windows x64")]
    public static void BuildWindows()
    {
        var options = new BuildPlayerOptions
        {
            scenes = new[] { "Assets/Scenes/Main.unity", "Assets/Scenes/Level1.unity" },
            locationPathName = "Builds/Windows/Game.exe",
            target = BuildTarget.StandaloneWindows64,
            options = BuildOptions.None,            // add BuildOptions.Development for a dev build
        };

        BuildReport report = BuildPipeline.BuildPlayer(options);
        BuildSummary summary = report.summary;

        if (summary.result != BuildResult.Succeeded)
            throw new System.Exception($"Build failed: {summary.totalErrors} errors");
        Debug.Log($"Build OK: {summary.totalSize} bytes in {summary.totalTime}");
    }
}
```

### 2. Headless / CI invocation

```bash
# Exit code is 0 on success; -quit ensures the editor closes; -nographics for build servers.
# -buildTarget makes the Editor start on that platform, so scripts compile with its defines.
Unity -batchmode -quit -nographics \
  -projectPath "/path/to/Project" \
  -buildTarget win64 \
  -executeMethod BuildScript.BuildWindows \
  -logFile -
```

### 3. Build a saved Build Profile

```csharp
using UnityEditor;
using UnityEditor.Build.Profile;
using UnityEditor.Build.Reporting;

public static class ProfileBuild
{
    [MenuItem("Build/Windows Release Profile")]
    public static void Build()
    {
        var profile = AssetDatabase.LoadAssetAtPath<BuildProfile>(
            "Assets/Settings/Build Profiles/WindowsRelease.asset");
        var options = new BuildPlayerWithProfileOptions
        {
            buildProfile = profile,                 // platform, scene list, defines from the asset
            locationPathName = "Builds/Windows/Game.exe",
            options = BuildOptions.None,
        };
        BuildReport report = BuildPipeline.BuildPlayer(options);
        if (report.summary.result != BuildResult.Succeeded)
            throw new System.Exception($"Build failed: {report.summary.totalErrors} errors");
    }
}
```

### 4. Protect stripped code with `link.xml`

```xml
<!-- Assets/link.xml — keep types the linker can't see are used (reflection, JSON, plugins). -->
<linker>
  <assembly fullname="MyGameRuntime" preserve="all"/>
</linker>
```

## Gotchas

- **A scene loads in the Editor but is missing in the build** — it isn't in the scene list
  (File → Build Profiles → Scene List, or the built profile's own list) or is disabled.
  `SceneManager.LoadScene` only sees listed scenes.
- **IL2CPP build fails on a fresh machine** — the platform C++ toolchain (e.g. Windows build
  tools, Android NDK) isn't installed. Mono has no such requirement.
- **`MissingMethodException`/`TypeLoadException` only in the build** — managed stripping removed
  reflection-only code. Lower the stripping level or add a `link.xml` preserve entry.
- **Treating "BuildPlayer returned" as success** — always check `BuildReport.summary.result`;
  it can return with errors.
- **Addressables content is stale/missing** — Addressables (`com.unity.addressables`) content
  is built by Build → Addressables or by `AddressableAssetSettings.BuildPlayerContent`. The
  **Build Addressables on Player Build** setting can do it during a player build, but when it
  is left at "Use global Settings" the result depends on each machine's Preferences — call the
  content build explicitly in CI, and check the profile's load path.
- **The build platform's code didn't compile in** — a scripted `BuildPlayer` for a target
  other than the active one keeps the active platform's `UNITY_*` defines, and define changes
  only apply after a domain reload. Switch platform first (in the Editor) or launch with
  `-buildTarget` (batch mode).
- **Google Play rejects the upload** — since 2026-08-31 new apps and updates must target API
  level 36 or higher. Check Player Settings → Other Settings → Target API Level if a project
  pinned an older level.
- **Build ignores scenes you added to the global list** — the Build Profile you build has its
  own Scene List. Edit that list; a profile without a Scene List uses the global one.
- **A Windows build from Unity 6.7 says `VCRUNTIME140.dll was not found` on players' PCs** —
  6.7 links the Visual C++ runtime dynamically and copies `vcruntime140.dll`,
  `vcruntime140_1.dll` and `msvcp140.dll` next to `UnityPlayer.dll`. An installer, patcher or
  upload script that ships only part of the folder drops them. Ship the whole folder; turn off
  Player → Publishing Settings → Copy Visual C++ runtime libraries
  (`PlayerSettings.Windows.copyVCRuntime`) only when the installer or Steam installs the
  runtime. Developer machines usually have it, so test on a clean PC.
- **Shipping a Development build** — `BuildOptions.Development` enables the profiler/debugging
  and is slower; use `BuildOptions.None` for release.

## References

- For a complete **multi-platform CI build script** (`-buildTarget` per platform, version
  stamping, argument parsing, exit codes), building a Build Profile from the command line, and
  an Addressables content-build call, read `references/ci-build-script.md`.
- Primary docs: `ScriptReference/BuildPipeline.BuildPlayer`, `ScriptReference/BuildPlayerWithProfileOptions`,
  the Manual pages "Editor command line arguments" and "Manage scenes in a build", and Unity
  Manual build sections (player settings, managed code stripping). For the forward-looking
  CoreCLR backend, see the experimental note at
  `https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/scripting-backends/coreclr`.

## Related skills

- `steam-publish` / `itch-publish` — distributing the player you just built.
- `unity-csharp-scripting` — editor scripting conventions used by build scripts.
- `unity-build-size` — finding and shrinking what makes a build, APK or Web build large.


## Skill: `unity-build-size`
*Source: awesome-gamedev-agent-skills-main*

# Unity build size

Bring a Unity player build under a size limit: measure the thing that is limited, fix the few
assets and settings that dominate it, rebuild, and prove the result runs. Targets **Unity 6.7 LTS
(6000.7)** and **6.3 LTS (6000.3)**; the scripts were exercised against glTFast 6.20.0 projects. Keep an existing project's
version from `ProjectSettings/ProjectVersion.txt`.

Script paths below are relative to this skill's folder. Both scripts are read-only, standard-library
Python 3.10+.

## 1. Pin what is limited

A build has several sizes, and fixing the wrong one wastes the user's time. Find out which file is
limited and by how much, then read **only** the matching reference:

| Target | What is usually limited | Read |
|--------|-------------------------|------|
| Browser (itch.io, portals, own site) | each file in `Build/` (itch.io: 200 MB per file) and the compressed download | [references/platform-web.md](references/platform-web.md) |
| Android (APK, AAB, Google Play) | the download Play computes from the AAB | [references/platform-android.md](references/platform-android.md) |
| iOS (App Store, TestFlight) | the thinned download per device | [references/platform-ios.md](references/platform-ios.md) |
| Windows, macOS, Linux (zip, jam, Steam) | the archive, the installed folder, or Steam patch size | [references/platform-desktop-steam.md](references/platform-desktop-steam.md) |

If the user names a number but not the file it applies to, ask that one question. With no hard
limit, pick what the user pays for (download, installed size, patch size) and say which one you
measured. Write down the current size of that file before you change anything: it is the
baseline you compare against.

## 2. Measure what ships

Build once (or use the last build of this Editor session) and summarize the Build Report:

```bash
python scripts/build_report.py ~/Library/Logs/Unity/Editor.log --top 20
```

Log paths: Windows `%LOCALAPPDATA%\Unity\Editor\Editor.log`, Linux
`~/.config/unity3d/Editor.log`, from Unity 6.5 `<project>/Logs/Editor.log` unless Use Global Editor
Log or `-useGlobalLog` is set, batch mode the `-logFile` path. Categories say *what kind* of data
dominates; the asset list says *which files*. The sizes are uncompressed and in MiB, so they are
not the download size: always compare against the file you measured in step 1.

When the Unity CLI is installed (`unity --version`), it can make the build and keep its log:
`unity build . --profile "<Build Profile name>" --output <output path> --log-file build.log`, then run
`build_report.py build.log`. Without it, use the Editor's Build Profiles window or the project's
build script.

## 3. Find the causes in the project

```bash
# --platform: the one you ship, as Standalone, Android, iPhone or WebGL
python scripts/check_unity_build_size.py path/to/Project --platform WebGL --max-texture-size 2048
```

Without the right `--platform`, that platform's texture overrides are not checked. Each
`WARNING` names a file, the setting, an estimated build cost and a `fix:` line; `NOTE`s are
context. The checker cannot know which assets a build references, so cross it with the Build
Report: an asset no shipped scene uses costs nothing.

## 4. Fix the biggest category first

Smallest change first, one category at a time, so the next measurement shows what each fix bought.

- **glTF/GLB with embedded images** (`gltf-embedded-texture`): glTFast ships them uncompressed,
  and they have no Texture Importer to fix. Run the checker's `fix:` command, or move the images
  out; read [references/gltf-textures.md](references/gltf-textures.md) before the first one.
- **Textures** (`uncompressed-texture`, `texture-max-size`): Compression Normal Quality and a lower
  Max Size, per platform if needed (Pattern below). An override with an explicit Format ignores
  Compression, so set that Format to Automatic or a compressed one. For download size on
  DXT/ETC formats, Use Crunch Compression shrinks the files further at some quality cost.
- **Audio** (`pcm-audio`): Vorbis for music and ambience, ADPCM for short effects, Force To Mono
  where stereo adds nothing.
- **Resources and StreamingAssets**: everything in a `Resources` folder ships whether or not it is
  loaded; `Assets/StreamingAssets` is copied byte for byte. Move out what nothing uses.
- **Meshes, animation, lightmaps**: Model Importer Mesh Compression for FBX/OBJ (glTF: reduce the
  source, `gltf-heavy-geometry`), animation compression on clips, and in the Lighting window a
  lower Max Lightmap Size and Lightmap Compression when lightmaps top the Textures category.
- **Scenes**: remove test scenes from the Scene List of the profile you build.
- **Code and engine size**: when native libraries, `.wasm` or managed DLLs top the list, apply the
  platform reference's settings; stripping levels and `link.xml` belong to `unity-build-pipeline`.
- **Packaging**: the platform reference covers player compression, store packaging and the debug
  folders that must not ship.

## 5. Rebuild, compare, prove

1. Build into an **empty** output folder (a stale folder or a leftover debug folder skews the size).
2. Rerun `build_report.py` and the checker; the categories you touched must have dropped. Measure
   the limited file from step 1 again and report before and after as numbers.
3. Launch the build the way players get it, reach gameplay, and look at the assets you shrank. The
   platform reference says how (a Web build needs a server). When you cannot run the target, build
   for your own platform and launch that, and say which one you tested.
4. For CI, `build_report.py build.log --budget-mb 400` exits 1 over budget, and also when the log
   has no complete size to compare. It checks the uncompressed total, so check the shipped file
   separately when the limit is on that file.

## Gotchas

- **Texture settings look fine but the build is still huge** → the textures sit inside `.glb`/`.gltf`
  models. Run the checker; `references/gltf-textures.md` has the fixes.
- **Textures in the Build Report are far larger than their `.meta` settings allow** → the Build
  Profiles window's Asset Import Overrides set Texture Compression to Force Uncompressed (or Force
  No Crunch). They are a local iteration shortcut the checker cannot see; clear them before a
  release build
  ([Build Profiles reference](https://docs.unity3d.com/6000.3/Documentation/Manual/build-profiles-reference.html)).
- **Running a `.gltf` fix for several models in one folder** → `gltf-transform` names the images it
  writes after the texture slot (`baseColor_1.png`) and overwrites existing ones, so every model
  ends up with the last one's textures. The checker's `fix:` line says when to move a model into
  its own folder first; follow it.
- **Normal maps look wrong after moving glTF images out** → they came in with sRGB on. Turn sRGB
  (Color Texture) off for every map except base color, emissive and the specular-glossiness pair.
- **LZ4HC made the zip smaller and the Steam patch huge** → Steam compresses downloads itself, and
  Unity's compressed player data spreads small changes across many chunks. On Steam and Android,
  leave Compression Method on Default; see the platform reference.
- **The Web build is several times the expected size** → it is a development build, which Unity
  never compresses.
- **Addressables content is missing from the Build Report's asset list** → local groups are built
  as bundles and copied into the player's `StreamingAssets/aa`; the player Build Report does not
  list the assets inside them. Use the Addressables Build Report window. Current Addressables
  versions build into `Library/`, so a leftover `Assets/StreamingAssets/aa` is stale and ships
  anyway; the Addressables changelog recommends deleting it
  ([changelog](https://docs.unity3d.com/Packages/com.unity.addressables@2.9/changelog/CHANGELOG.html)).
- **An `uncompressed-texture` warning on a sprite you packed** → a sprite in a Sprite Atlas ships
  with the atlas's settings; check the atlas instead.
- **Textures look soft after lowering Max Size** → that texture fills more screen pixels than the
  limit; give it a higher Max Size and lower something less visible.
- **The checker reports a `Git LFS pointer` model** → the clone has pointer files; run
  `git lfs pull` before measuring anything.

## Pattern: texture limits in bulk (Editor script)

Commit first: this changes import settings, and the diff is the review. Place under any `Editor`
folder. It skips small textures, as the checker does, so pixel art and UI icons keep their settings.

```csharp
using UnityEditor;
using UnityEngine;

public static class TextureBudget
{
    const int MaxSize = 2048;
    const int MinEdgeToCompress = 1024;

    [MenuItem("Tools/Build Size/Compress Large Textures")]
    static void CompressLargeTextures()
    {
        AssetDatabase.StartAssetEditing();   // one reimport pass instead of one per texture
        try
        {
            foreach (string guid in AssetDatabase.FindAssets("t:Texture2D", new[] { "Assets" }))
            {
                string path = AssetDatabase.GUIDToAssetPath(guid);
                if (AssetImporter.GetAtPath(path) is not TextureImporter importer)
                    continue;   // sub-assets of models (glTFast) have no TextureImporter
                importer.GetSourceTextureWidthAndHeight(out int width, out int height);
                if (Mathf.Max(width, height) < MinEdgeToCompress)
                    continue;

                bool changed = false;
                if (importer.maxTextureSize > MaxSize) { importer.maxTextureSize = MaxSize; changed = true; }
                if (importer.textureCompression == TextureImporterCompression.Uncompressed)
                {
                    importer.textureCompression = TextureImporterCompression.Compressed;
                    changed = true;
                }
                if (changed)
                {
                    importer.SaveAndReimport();
                    Debug.Log($"Compressed {path}");
                }
            }
        }
        finally
        {
            AssetDatabase.StopAssetEditing();
        }
    }
}
```

This changes the default settings, which apply to every platform without an override. For one
platform, use `importer.GetPlatformTextureSettings("Android")`, set `overridden = true`,
`maxTextureSize` and `textureCompression`, then `importer.SetPlatformTextureSettings(settings)`.

## Optional helpers

This skill works with files and the Editor log alone. When they are installed, these save steps:

- **Unity CLI** (`unity`, 1.0 or later; the Unity Hub installs it): builds with a kept log
  (step 2) and `unity build run` to launch the last build, including a Web build on a local server
  ([Unity CLI docs](https://docs.unity.com/en-us/unity-cli)).
- **Unity's official agent skills** ([Unity-Technologies/skills](https://github.com/Unity-Technologies/skills)):
  `optimize-web` and `optimize-audio` apply Player and audio settings through a live Editor,
  `project-auditor-fixes` runs Project Auditor. Use them for the Editor-side changes, and keep
  this skill's measure-and-compare loop around them.

## Resources

- `scripts/check_unity_build_size.py --help`: the project check. `--json` for tools, `--strict` to
  fail on warnings.
- `scripts/build_report.py --help`: Build Report summary; `--top`, `--json`, `--budget-mb`.
- [references/gltf-textures.md](references/gltf-textures.md): glTFast embedded images, size table,
  the two fixes, heavy geometry.
- Unity manual: [Reducing the file size of a build](https://docs.unity.com/en-us/engine/6000.3/manual/building-and-publishing/reducing-filesize),
  [Reserved folder names](https://docs.unity3d.com/6000.3/Documentation/Manual/SpecialFolders.html),
  [Include additional files in a build](https://docs.unity3d.com/6000.3/Documentation/Manual/StreamingAssets.html).

## Related skills

- `unity-build-pipeline`: build scripts, CI, scripting backend, managed stripping, Addressables setup.
- `performance-optimization`: runtime memory and frame time.
- `create-game-assets`: making textures at the right size before import.
- `steam-publish` / `itch-publish`: uploading the packaged build.


## Skill: `unity-csharp-scripting`
*Source: awesome-gamedev-agent-skills-main*

# Unity C# Scripting (MonoBehaviour)

Write correct gameplay scripts for Unity 6.7 LTS (6000.7) and 6.3 LTS (6000.3), C# 9 on .NET
Standard 2.1, keep the project's `.meta` files intact, and prove the result compiles and
behaves without opening the Editor by hand.

## When to use

- Authoring or fixing a `MonoBehaviour`: lifecycle callbacks, component references,
  serialized fields, coroutines, `async` with `Awaitable`.
- Creating, moving, renaming or deleting scripts and assets from the file system.
- Compiling or testing a Unity project from a terminal or CI, for any Unity skill.
- The project has `Assets/`, `ProjectSettings/` and `*.cs` files.

**When not to use:** rigidbodies and collision response → `unity-physics`; reading player
input → `unity-input-system`; shared data assets and config → `unity-scriptableobjects`;
Animator parameters → `unity-animation`; building players → `unity-build-pipeline`.

## Workflow

1. **Read the project's versions first.** `ProjectSettings/ProjectVersion.txt` gives the
   Editor version; `Packages/manifest.json` the packages; any `*.asmdef` files tell you which
   assembly a new script lands in. Keep the project's version unless asked to upgrade. On
   a Unity 6 Editor other than 6000.7 or 6000.3, check any API you are unsure of in that version's docs:
   grep `https://docs.unity3d.com/<major.minor>/Documentation/ScriptReference/xrefmap.yml` for
   the member, then read its page under
   `https://docs.unity.com/en-us/engine/<major.minor>/script-reference/` (for example
   `unityengine/rigidbody2d/addforce.md`). Before Unity 6, read
   `https://docs.unity3d.com/<major.minor>/Documentation/ScriptReference/<Class>.<Member>.html`
   instead. Package docs are in `Library/PackageCache/<package>@*/Documentation~/`.
2. **Pick the callback by purpose.** `Awake` caches references to its own components;
   `OnEnable`/`OnDisable` subscribe and unsubscribe; `Start` wires things that depend on other
   objects' `Awake`; `FixedUpdate` is physics; `LateUpdate` follows movement (cameras).
3. **Expose tunables with `[SerializeField] private`** so designers can edit them and other
   code cannot. A plain class needs `[System.Serializable]` to show up.
4. **Move every file with its `.meta`.** A `.meta` holds the asset's GUID; a new `.meta` means
   a new GUID and every reference to the old one shows "Missing script". A brand-new file needs
   no `.meta`: Unity writes one on the next import. Keep each `MonoBehaviour` or
   `ScriptableObject` class in a file of the same name.
5. **Run the checker:** `python scripts/check_unity_project.py <project-dir>` (`--json` for
   machine-readable output). Fix every `ERROR` (duplicate or malformed GUIDs, files moved
   without their `.meta`, missing script references) and re-run until it exits 0. Run it from
   this skill's directory or resolve the installed path first; it needs Python 3.10+ only,
   reads text-serialized assets and never writes. `--help` lists the checks and exit codes.
6. **Compile.** Check the connected Editor’s console from a saved cursor, or import in batch
   mode and look for `error CS` diagnostics. A clean file check cannot prove compilation.
7. **Prove the behavior.** Use EditMode for logic and PlayMode for a change needing frames.
   In a connected Editor verify frame progression and a gameplay effect. For NUnit 3 XML use
   `python scripts/check_test_results.py playmode.xml --json`. See
   `references/agent-checks.md` for CLI discovery, playback, a test assembly and exit codes.
   Report which checks ran and any remaining gaps.

## Patterns

### 1. Serialized fields that survive refactors

```csharp
using UnityEngine;
using UnityEngine.Serialization;

public class Turret : MonoBehaviour
{
    [SerializeField, Range(0.1f, 5f)] private float fireInterval = 0.5f;

    // Renamed from "range": without this attribute every scene and prefab loses the value.
    [FormerlySerializedAs("range")]
    [SerializeField] private float maxRange = 12f;

    [System.Serializable]
    public class Stats { public int hp = 100; public int armor = 0; }

    [SerializeField] private Stats stats = new();
}
```

### 2. A coroutine you can stop exactly

```csharp
private Coroutine _spawnLoop;

private void OnEnable()  => _spawnLoop = StartCoroutine(SpawnLoop());
private void OnDisable() { if (_spawnLoop != null) StopCoroutine(_spawnLoop); }

private System.Collections.IEnumerator SpawnLoop()
{
    var wait = new WaitForSeconds(1f);   // allocate once, reuse
    while (true) { Spawn(); yield return wait; }
}

private void Spawn() { }
```

For `async`/`await` with `Awaitable`, the full execution order and custom yield
instructions, read `references/lifecycle-and-coroutines.md`.

### When a Unity build hitches regularly

Use the CPU Profiler on a development player. On a repeatable route, compare a normal
frame with a hitch. Inspect `GC.Alloc` call stacks and the collector's work across the
preceding frames. A collection may be paying for allocations made by many earlier updates.
If the hot path builds a list every tick, try a reusable list with `Clear()` and check
that nobody retains the previous contents. Replay the same route with diagnostic call
stacks off. Compare allocation rate, worst frames and retained memory. For a spike with
no collector activity, investigate other causes with `performance-optimization`.

## Gotchas

- **`?.` and `??` on a destroyed object.** Unity overrides `==` so a destroyed object equals
  `null`, but `?.`, `??` and `is null` skip that override and see a live reference. Use
  `if (target)` or `target == null` for anything derived from `UnityEngine.Object`.
- **Renaming a serialized field wipes its saved values.** Add `[FormerlySerializedAs("old")]`
  (namespace `UnityEngine.Serialization`) when you rename.
- **"Missing script" after a refactor.** The `.meta` stayed behind, was regenerated, or the
  class name no longer matches the file name. The checker reports all three.
- **Physics in `Update`.** Forces or `MovePosition` outside `FixedUpdate` jitter and depend on
  frame rate. Read input in `Update`, apply it in `FixedUpdate`.
- **Order between objects.** All `Awake` calls finish before any `Start`, but the order among
  `Awake`s (and among `Start`s) is undefined unless Script Execution Order is set. Do
  cross-object wiring in `Start`.
- **Coroutines stop when the GameObject is deactivated.** `SetActive(false)` kills them;
  setting only the component's `enabled = false` does not. Restart in `OnEnable` if needed.
- **An `async` method keeps running after its object is destroyed.** Pass
  `destroyCancellationToken` to `Awaitable` waits (they then throw
  `OperationCanceledException`), and await each `Awaitable` instance only once: they are
  pooled.
- **Obsolete warnings on `FindObjectOfType`/`FindObjectsOfType`.** Use `FindAnyObjectByType`
  or `FindObjectsByType(FindObjectsSortMode.None)` on 6.3. From 6.4 (so on 6.7),
  `FindFirstObjectByType` and the `FindObjectsSortMode` overload are obsolete too: use
  `FindAnyObjectByType` and `FindObjectsByType<T>()`. All of them scan the scene; cache the
  result.
- **Static fields and events keep values from the last Play run.** Projects created in
  Unity 6.6 or later, and 6.7 projects made with `-createProject` or from a script, enter
  Play mode without a domain reload (Project Settings → Editor → When entering Play Mode:
  Reload Scene only). Statics and static event subscribers then carry over between runs,
  which a build never does. Reset them in a
  `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` method,
  or mark them `[AutoStaticsCleanup]` (namespace `Unity.Scripting.LifecycleManagement`, 6.5+;
  the class and any class it is nested in must be `partial`, with no static constructor). Existing projects keep their old setting when upgraded.
- **Repeated `GetComponent` in hot paths.** Cache stable references in `Awake`, and profile
  before treating an occasional lookup as the bottleneck.
- **The first `Update` can run in the same frame as `Start`.** Guard fields that other objects
  set later.

## References

- Read `references/agent-checks.md` before compiling or testing a project from the command
  line: Unity CLI commands, batch-mode commands, test assembly files, log locations and how to
  read NUnit results.
- Read `references/lifecycle-and-coroutines.md` when ordering matters across callbacks, or
  for coroutine yield instructions, `CustomYieldInstruction` and the `Awaitable` equivalents
  of coroutine waits.
- `scripts/check_unity_project.py`: run it (step 5); treat it as a black box and use `--help`
  instead of reading the source.

## Related skills

- `unity-physics`: `Rigidbody`, collisions and `FixedUpdate` motion.
- `unity-input-system`: reading player input into these scripts.
- `unity-scriptableobjects`: sharing data between scripts without singletons.

## Version notes

The C# guidance was checked against Unity 6000.3.29f1 on 2026-11-30. On 2026-12-16 the
APIs it names were checked against the 6000.7.0f1 C# reference source, the
[Unity 6.7 upgrade guide](https://docs.unity.com/en-us/engine/6000.7/manual/upgrade-guides/upgrade-guide-unity67)
and the [6000.7.0f1 release notes](https://unity.com/releases/editor/whats-new/6000.7.0f1);
only the `Find*` and Play mode changes below differ from 6.3. On 2026-12-14 the CLI
workflow was reviewed against [Unity’s official skills](https://github.com/Unity-Technologies/skills).
The XML helper was tested with fixtures. These checks did not run a Unity Editor, so an
Editor run is still needed for project behavior.

- [6000.3.30f1](https://unity.com/releases/editor/whats-new/6000.3.30f1) fixes a
  serialization issue with file-based namespaces. Before resaving affected assets or
  changing GUIDs, reproduce on a copy with the matching editor and check patch notes.
- `FindObjectsOfType` is obsolete in 6.3; `FindFirstObjectByType` and
  `FindObjectsByType(FindObjectsSortMode)` become obsolete in 6.4 and still are in 6.7.
  Source: Unity C# reference source, `Runtime/Export/Scripting/UnityEngineObject.bindings.cs`
  at tags 6000.3.29f1, 6000.4.12f1 and 6000.7.0f1
  (https://github.com/Unity-Technologies/UnityCsReference).
- Play mode without a domain reload is the default for new projects from 6.6. The 6000.7.0f1
  release notes extend it to projects made with `-createProject`, from script code, or with no
  `ProjectSettings/EditorSettings.asset`; existing projects are unaffected. Manual:
  [Enter Play mode without domain reload](https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/code-reload-serialization/code-reload/code-reloading-editor/domain-reloading).
- `?.`/`??` caveat: Scripting API `Object` page
  (https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/object).
- Event order: https://docs.unity.com/en-us/engine/6000.3/manual/scripting/managing-update-order/execution-order
- Unity CLI 1.1.0 and `com.unity.pipeline` 1.0.1. Exit codes:
  https://docs.unity.com/en-us/unity-cli/reference/output-formats. Commands:
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html
- Test runner command line (`-runTests` does not support `-quit`):
  https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/test-framework-introduction/reference-command-line


## Skill: `unity-input-system`
*Source: awesome-gamedev-agent-skills-main*

# Unity Input System

Read input through the Input System package (`com.unity.inputsystem`), which replaces the
legacy `Input.GetAxis`/`Input.GetKey` Input Manager. Targets Unity 6.7 LTS (6000.7), where
the Input System is a core package that ships with the Editor, and Unity 6.3 LTS (6000.3),
where projects use the 1.20.x package from the registry.

## When to use

- Movement, jump and fire input; action maps and control schemes; a `PlayerInput`
  component; reading a `Vector2` from a stick or WASD; one set of actions for gamepad,
  keyboard and touch; the Unity rebinding API.
- `Packages/manifest.json` lists `com.unity.inputsystem`, or the project has an
  `*.inputactions` asset.

**When not to use:** input architecture across engines (buffering, remapping screens,
dead-zone design) → `input-systems`; moving the character once you have the vector →
`unity-physics` / `unity-csharp-scripting`.

## Workflow

1. **Read Active Input Handling from the file.** `ProjectSettings/ProjectSettings.asset` has
   `activeInputHandler: 0` (old Input Manager only), `1` (Input System only) or `2` (both).
   The package receives nothing at `0`, and any leftover `Input.GetAxis` call throws at `1`.
   Grep `Assets/` for `Input.Get` before choosing `1`; changing the value restarts the Editor,
   so tell the user.
2. **Reuse the project-wide actions.** New Unity 6 projects usually ship
   `Assets/InputSystem_Actions.inputactions`, assigned as project-wide actions, with a
   `Player` map (`Move`, `Look`, `Attack`, `Interact`, `Crouch`, `Jump`, `Previous`, `Next`,
   `Sprint`) and a `UI` map. Add to it rather than creating a second asset.
3. **Edit the asset as JSON when the Editor is closed.** An `.inputactions` file is JSON:
   `maps[].actions[]` (`name`, `type`, `expectedControlType`) and `maps[].bindings[]`
   (`path` such as `<Keyboard>/space`, `action`, `groups` for control schemes, `isComposite`
   and `isPartOfComposite` for WASD). Give each new action and binding a fresh `id` GUID like
   the existing entries, keep the file valid JSON, and re-read it after writing.
4. **Choose one way to read it:**
   - **Project-wide actions in code**, `InputSystem.actions.FindAction("Player/Move")`: no
     asset reference to wire and the actions start enabled. The default for new code.
   - **`PlayerInput` component** when the project already uses it, or for local co-op
     (`PlayerInputManager` gives each joining device its own player).
   - **An `InputActionReference` or a separate asset** when a tool or system needs its own
     actions; you `Enable()` and `Disable()` them yourself.
5. **Switch action maps for context** (gameplay vs menu) instead of guarding every handler.
6. **Verify** with the checks below.

## Patterns

### 1. Project-wide actions, polled

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerControls : MonoBehaviour
{
    private InputAction _move, _jump;

    private void Awake()
    {
        _move = InputSystem.actions.FindAction("Player/Move");
        _jump = InputSystem.actions.FindAction("Player/Jump");
    }

    private void Update()
    {
        Vector2 move = _move.ReadValue<Vector2>();       // continuous value
        if (_jump.WasPressedThisFrame()) { /* jump */ }  // edge, true for one frame
    }
}
```

### 2. Callbacks and map switching

```csharp
private InputActionMap _player, _ui;

private void Awake()
{
    _player = InputSystem.actions.FindActionMap("Player");
    _ui = InputSystem.actions.FindActionMap("UI");
}

private void Start() => _ui.Disable();   // project-wide actions enable every map at startup

private void OnEnable()  => _player.FindAction("Attack").performed += OnAttack;
private void OnDisable() => _player.FindAction("Attack").performed -= OnAttack;

private void OnAttack(InputAction.CallbackContext ctx) { /* attack once per press */ }

public void OpenMenu()  { _player.Disable(); _ui.Enable(); }
public void CloseMenu() { _ui.Disable(); _player.Enable(); }
```

### 3. `PlayerInput` with Send Messages

`PlayerInput` with Behavior = Send Messages calls `On<ActionName>(InputValue)` on scripts on
the same GameObject: `void OnMove(InputValue v) => _move = v.Get<Vector2>();`,
`void OnJump(InputValue v) { if (v.isPressed) Jump(); }`. Broadcast Messages also reaches
children; Invoke Unity Events and Invoke C# Events need no naming convention.

## Verify

- **No Editor needed:** parse the `.inputactions` JSON and confirm every name your code passes
  to `FindAction`/`FindActionMap` exists (for `"Player/Jump"`, a map `Player` with an action
  `Jump`), and that composites have all their parts. Confirm `activeInputHandler` matches
  the code.
- **Tests:** the package's `InputTestFixture` adds virtual devices and presses controls from
  code. List `com.unity.inputsystem` under `"testables"` in `Packages/manifest.json` and add
  `Unity.InputSystem` and `Unity.InputSystem.TestFramework` to the test `.asmdef` (assembly
  setup is in `unity-csharp-scripting`):

  ```csharp
  using NUnit.Framework;
  using UnityEngine.InputSystem;

  public class JumpInputTests : InputTestFixture
  {
      [Test]
      public void SpaceTriggersJump()
      {
          var keyboard = InputSystem.AddDevice<Keyboard>();
          var jump = new InputAction("Jump", InputActionType.Button, "<Keyboard>/space");
          int performed = 0;
          jump.performed += _ => performed++;
          jump.Enable();

          Press(keyboard.spaceKey);

          Assert.That(performed, Is.EqualTo(1));
      }
  }
  ```

- **Unity CLI with the game running:** `unity command runtime simulate_key` injects a key
  press (for example `Space`) through the Input System into the running app, if
  `unity command --query simulate` lists it for your target. Read the effect back with
  `unity command script eval`, and check the flags with `--help`.
- **Hardware.** Use Window > Analysis > Input Debugger on a connected device to check
  that the physical control reaches the expected action. Exercise a press, hold, release
  and reconnect where relevant. Identify bindings verified only by simulation.

## Gotchas

- **No input at all.** `activeInputHandler` is `0`, or the action or map was never enabled.
  Project-wide actions and `PlayerInput`'s default map start enabled; actions from any other
  asset do not.
- **Gameplay actions fire while a menu is open.** Project-wide actions enable every map at
  startup, including when `PlayerInput` uses that asset. Disable the maps you do not want in
  `Start` (pattern 2).
- **`FindAction` returns null.** The name or `Map/Action` path does not exist in that asset,
  or you edited a different asset than the one assigned as project-wide actions (Project
  Settings > Input System Package).
- **`InvalidOperationException` about the `UnityEngine.Input` class.** Old `Input.GetAxis`/
  `GetKey` code runs while `activeInputHandler` is `1`. Port it, or set `2` while you migrate.
- **Buttons read 0 with `ReadValue`.** Presses are edges. Use `performed` or
  `WasPressedThisFrame()`, and read actions in `Update`: `WasPressedThisFrame` in
  `FixedUpdate` misses presses or sees them twice.
- **Send Messages handlers never fire.** The script must be on the same GameObject as the
  `PlayerInput`; Broadcast Messages reaches children.
- **Handlers run twice.** `OnEnable` subscribed again without an `OnDisable` unsubscribe.
- **Touch or gamepad not detected.** The device is not in any control scheme the
  `PlayerInput` allows, or a 2D Vector composite is missing a part.
- **No Input System in a new 6.7 project.** Projects made from a template include it; an
  empty project does not, so add it with the Package Manager. On 6.7 its version follows
  the Editor; the 1.20.x registry versions are for Unity 6.6 and earlier.

## References

- Read `references/rebinding.md` when adding "press a key to rebind", saving and loading
  binding overrides, or split-screen local multiplayer with `PlayerInputManager`.

## Related skills

- `input-systems`: engine-neutral input architecture, buffering and remapping design.
- `unity-csharp-scripting`: the MonoBehaviour around these handlers and test assemblies.
- `unity-physics`: applying the input vector to a rigidbody.

## Version notes

Last verified: 2026-12-16 against the Unity 6.7 package docs and release notes. The package
source checks below are from 2026-11-30. No Unity Editor was run.

- Unity 6.7 makes the Input System a core package, released with the Editor; the 1.20.x
  package is the version for Unity 6.6 and earlier (6000.7.0f1 release notes, Input changes).
  Its manual for 6.7 (https://docs.unity3d.com/Packages/com.unity.inputsystem@6.7/manual/index.html)
  says template projects include it and empty projects do not, and its Installation and
  Testing pages still describe Active Input Handling and `InputTestFixture`.
- `com.unity.inputsystem` 1.20.2 (released 2026-12-03, minimum Unity 6000.0) is the latest
  version in the Unity package registry (https://packages.unity.com/com.unity.inputsystem).
  The project-wide actions template, `activeInputHandler` values 0/1/2 and `InputTestFixture`
  were checked in the 1.20.1 package source and its `Documentation~` pages (Testing,
  set-up-test-assemblies, write-tests).
- Manual: https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/index.html
- `runtime simulate_key` is a `com.unity.pipeline` command, checked against 1.0.1:
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html


## Skill: `unity-navmesh`
*Source: awesome-gamedev-agent-skills-main*

# Unity NavMesh (AI Navigation)

Give NPCs pathfinding in Unity 6.7 LTS (6000.7) and 6.3 LTS (6000.3) with the AI Navigation
package 2.0: bake walkable surfaces, move agents around obstacles, and prove the mesh and
paths exist by reading them back.

> **Version trap:** the old built-in Navigation window (Object and Bake tabs, the "Navigation
> Static" flag) is gone. Baking is component-based: a `NavMeshSurface`
> (`Unity.AI.Navigation`, package `com.unity.ai.navigation`) holds the bake settings and the
> baked data. The package's **Window > AI > Navigation** only edits agent types and areas.
> The runtime API (`NavMeshAgent`, `NavMesh`, `NavMeshObstacle`) stays in `UnityEngine.AI`.

## When to use

- An agent needs to walk, chase or patrol to a target; a level needs a baked surface;
  doors or crates should block paths at runtime; you need to know whether a target is
  reachable.
- The project has `com.unity.ai.navigation`, a `NavMeshSurface`, or scripts using
  `UnityEngine.AI`.

**When not to use:** the decision of when and where to move → `game-ai` or
`ai-behavior-trees-utility-ai`; force-driven or kinematic movement that is not pathfinding →
`unity-physics`. If Unity's official `initialize-ai-navigation` skill is installed and an
Editor is connected, it can add and bake the components for you; this skill still owns the
agent code and the checks.

## Workflow

1. **Gate on the package.** Look for `com.unity.ai.navigation` in
   `Packages/packages-lock.json`, not only `manifest.json`: a package the Editor has not
   resolved yet produces the same "type not found" errors as one that was never added. If it
   is missing, ask before adding it to `manifest.json`.
2. **Take inventory before adding anything.** Grep the scenes for `NavMeshSurface`,
   `NavMeshAgent`, `NavMeshObstacle`, `NavMeshLink` and the deprecated `OffMeshLink`. Agent
   types (radius, height, step, slope) and area names live in
   `ProjectSettings/NavMeshAreas.asset` (`m_Settings`, `areas`).
3. **Bake the surface.** Pick one path:
   - Unity CLI with a ready Editor: no command bakes a `NavMeshSurface` yet.
     `navmesh bake_surfaces` is a stub that always fails in `com.unity.pipeline` 1.0 and 1.1, and
     `navmesh bake` is the old built-in bake. Use another path below, then verify with the
     CLI (step 6).
   - Procedural or streamed levels: call `surface.BuildNavMesh()` after the geometry exists
     (pattern 3). Nothing is saved to disk.
   - With editor access, select the GameObject with `NavMeshSurface` and use **Bake**,
     then verify the saved asset (step 6). Flag a pending bake if the editor is offline.
   Re-bake whenever geometry, `NavMeshModifier`s or agent settings change.
4. **Add a `NavMeshAgent`** whose agent type matches the baked one, spawned on the mesh.
   Drive it with `SetDestination`; detect arrival with `pathPending` and `remainingDistance`.
5. **Block paths at runtime** with `NavMeshObstacle` and `carving = true` instead of a rebake.
   Bridge separate islands (ledges, gaps) with a `NavMeshLink`.
6. **Verify** with the checks below.

## Patterns

### 1. Chase with a re-path timer

```csharp
using UnityEngine;
using UnityEngine.AI;

[RequireComponent(typeof(NavMeshAgent))]
public class Chaser : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private float repathInterval = 0.2f;
    private NavMeshAgent _agent;
    private float _nextRepath;

    private void Awake() => _agent = GetComponent<NavMeshAgent>();

    private void Update()
    {
        if (!target || Time.time < _nextRepath) return;
        _nextRepath = Time.time + repathInterval;
        _agent.SetDestination(target.position);
    }

    // pathPending guards the frames before the first path exists.
    public bool HasArrived() =>
        !_agent.pathPending && _agent.remainingDistance <= _agent.stoppingDistance;
}
```

### 2. Check reachability before committing

```csharp
public static bool CanReach(NavMeshAgent agent, Vector3 destination)
{
    var path = new NavMeshPath();
    agent.CalculatePath(destination, path);
    return path.status == NavMeshPathStatus.PathComplete;   // Partial means another island
}
```

### 3. Bake at runtime and bridge a gap

```csharp
using Unity.AI.Navigation;
using UnityEngine;

public class LevelNav : MonoBehaviour
{
    [SerializeField] private NavMeshSurface surface;

    // Call after spawning the level geometry.
    public void Rebuild() => surface.BuildNavMesh();

    // One-way drop from a ledge to the floor below.
    public NavMeshLink AddDrop(Vector3 ledge, Vector3 landing)
    {
        var link = gameObject.AddComponent<NavMeshLink>();
        // Points are local to this GameObject; the link ignores its scale.
        Quaternion toLocal = Quaternion.Inverse(transform.rotation);
        link.startPoint = toLocal * (ledge - transform.position);
        link.endPoint = toLocal * (landing - transform.position);
        link.width = 1f;
        link.bidirectional = false;
        return link;
    }
}
```

## Verify

Say which path you used.

- **Unity CLI with a ready Editor:** after the bake, read the mesh and a real path back:

  ```bash
  unity command script eval --code 'var t = UnityEngine.AI.NavMesh.CalculateTriangulation(); return "triangles=" + t.indices.Length / 3;'
  unity command script eval --code 'var p = new UnityEngine.AI.NavMeshPath(); UnityEngine.AI.NavMesh.CalculatePath(GameObject.Find("Enemy").transform.position, GameObject.Find("Player").transform.position, UnityEngine.AI.NavMesh.AllAreas, p); return p.status.ToString();'
  ```

  Zero triangles means nothing is baked or loaded. In Play mode, also read
  `agent.isOnNavMesh` and `agent.pathStatus` for each agent. Find current command names with
  `unity command --query navmesh`.
- **No CLI:** a baked surface stores a reference in the scene file. Grep the `.unity` for the
  surface's `m_NavMeshData:` line; `{fileID: 0}` means it was never baked or was cleared, and a
  `guid:` means baked data exists (check that asset file is present). Then write a PlayMode
  test that loads the scene, calls `NavMesh.CalculatePath` between two known points and
  asserts `PathComplete`; run it as described in `unity-csharp-scripting`.
- **Movement.** In a PlayMode test, wait a bounded time for `pathPending` to clear
  and `pathStatus` to be `PathComplete`. Verify arrival within stopping distance.
  Include a blocked route to prove the agent recovers or stops within a timeout.

## Gotchas

- **Looking for the Bake tab or Navigation Static.** Removed with AI Navigation 2.0. Bake
  from a `NavMeshSurface`.
- **Routes through a forest vanished after a re-bake.** Since AI Navigation 2.0.16 a bake
  includes the trees painted on a terrain. Keep a tree out with a `NavMeshModifier` set to
  Remove Object on its prefab.
- **Agent does not move or warps to the origin.** It is not on the baked mesh, or no surface
  is baked or enabled (only enabled surfaces on active GameObjects load their data). Snap the
  spawn with `NavMesh.SamplePosition` and move it with `agent.Warp`, not the Transform.
- **`PathPartial`.** The target is on another island. Add a `NavMeshLink` or extend the
  geometry so one surface covers both; a partial path only reaches the near edge.
- **Agents ignore new geometry.** The mesh is baked data. Runtime props need a carving
  `NavMeshObstacle` or a `BuildNavMesh()`.
- **An NPC with a Rigidbody jitters or drifts.** The agent and a non-kinematic `Rigidbody`
  both move the Transform. Make the body kinematic while the agent is in control.
- **An agent with a `NavMeshObstacle` on the same GameObject spins or slides.** It avoids
  itself. Enable only one at a time, for example switch the agent off and the obstacle on
  when the NPC stops for good.
- **Agent size does not match the baked agent type.** It gets stuck in gaps or floats. Keep
  the agent's type, radius and height consistent with the surface's agent type.
  With several agent types, check that `agent.agentTypeID` equals `surface.agentTypeID`, and
  query with a `NavMeshQueryFilter` that sets both `agentTypeID` and `areaMask`.
- **Everyone takes the door, or nobody avoids the water.** Mark the area with a
  `NavMeshModifier` or `NavMeshModifierVolume` and re-bake. Block it for one agent with
  `agent.areaMask &= ~(1 << NavMesh.GetAreaFromName("Door"))`, or make it less attractive with
  `agent.SetAreaCost(NavMesh.GetAreaFromName("Water"), 3f)` (at least 1). The lookup returns -1
  for an unknown name. A cost changes the route, not the speed, and disabling the agent resets it.
- **`OffMeshLink` in old scenes.** Deprecated in AI Navigation 2.0 and gone from the Add
  Component menu. Replace it with `NavMeshLink`, which adds Transform endpoints and an
  `activated` flag.
- **`SetDestination` every frame for many agents.** Wasted path queries; re-path on a timer
  (pattern 1) or when the target moved more than a threshold.
- **Agents jitter against each other.** Tune `avoidancePriority` and the obstacle avoidance
  quality, or use an obstacle for blockers that never move.

## References

- AI Navigation manual: https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/index.html
  (read the `NavMeshSurface`, `NavMeshLink` and "Use NavMesh Agent with other components"
  pages when changing bake settings or mixing agents with physics).

## Related skills

- `game-ai`: engine-neutral decisions (FSM, steering, perception) that use this movement.
- `unity-csharp-scripting`: the MonoBehaviour around the agent, test assemblies and the
  `.meta` checker.
- `tower-defense`, `fps-shooter`: genres that combine pathfinding with gameplay.

## Version notes

Last verified: 2026-11-30. On 2026-12-16 the runtime API and package versions below were
checked again for Unity 6.7 against the 6000.7.0f1 source, release notes and upgrade guide.
No Unity Editor was run.

- AI Navigation 2.0.17 (released 2026-11-23) is the latest 2.0 package for Unity 6000.0 and
  later, per the Unity package registry (https://packages.unity.com/com.unity.ai.navigation),
  and the version Unity 6000.7.0f1 ships.
  `NavMeshSurface.m_NavMeshData`, `NavMeshLink` properties and `BuildNavMesh` were checked in
  the 2.0.17 package source.
- `OffMeshLink` deprecation: https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/whats-new.html
- `navmesh bake_surfaces` is a stub that always fails in `com.unity.pipeline` 1.0.1 and
  1.1.0:
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.1/manual/commands/baking.html
- Runtime API checked in the Unity C# reference source at tags 6000.3.28f1 and 6000.7.0f1,
  `Modules/AI/` (`NavMesh.CalculateTriangulation`, `CalculatePath`, `SamplePosition`,
  `NavMeshAgent.isOnNavMesh`).
- Areas, costs and agent types were checked on 2026-12-27 against Unity's docs, not in an Editor:
  https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/AreasAndCosts.html
- Unity 6.7 makes the experimental jobs API `UnityEngine.Experimental.AI` (`NavMeshQuery`,
  `NavMeshWorld`) obsolete. Its replacement is `Unity.AI.Navigation.LowLevel` (`NavWorld`,
  `NavQueryBuffer`), with renamed types and no automatic upgrade; wrap version-specific code
  in `#if UNITY_6000_7_OR_NEWER`. This skill does not use either API. Source:
  [Upgrade to Unity 6.7](https://docs.unity.com/en-us/engine/6000.7/manual/upgrade-guides/upgrade-guide-unity67).


## Skill: `unity-physics`
*Source: awesome-gamedev-agent-skills-main*

# Unity Physics (3D PhysX and 2D)

Make objects move, collide and detect each other in Unity 6.7 LTS (6000.7) and 6.3 LTS
(6000.3). Unity has two separate physics engines: 3D (`Rigidbody`, `Collider`, `Physics`) and 2D (`Rigidbody2D`,
`Collider2D`, `Physics2D`). They never interact: a `Rigidbody2D` falls straight through a
`BoxCollider`, and 3D callbacks never fire on 2D objects.

## When to use

- Giving an object physical motion, responding to collisions or triggers, setting up layers,
  ray or shape casts for ground checks and line of sight, joints, kinematic movers.
- The project's scenes or prefabs contain `Rigidbody`/`Collider` or `Rigidbody2D`/`Collider2D`.

**When not to use:** cross-engine feel (fixed timestep choice, jitter strategy, tunnelling
trade-offs) → `physics-tuning`; Tilemap Collider 2D and composite merging →
`unity-tilemap-2d`; pathfinding agents → `unity-navmesh`; reading the input that drives
movement → `unity-input-system`. If Unity's official `fix-3d-physics-collisions` or
`create-2d-physics` skill is installed and an Editor is connected, it can drive the Editor for
scene setup; this skill still owns the API and the code.

## Workflow

1. **Find out which engine the object uses before touching code.** Grep the scene or prefab
   YAML for a `Rigidbody2D:` or `Rigidbody:` document header (and `BoxCollider2D:` vs
   `BoxCollider:`). Mixed 2D and 3D components on interacting objects are a bug, not a design.
2. **Read the physics settings as text, not through the Inspector.** 3D settings live in
   `ProjectSettings/DynamicsManager.asset` (`m_QueriesHitTriggers`, `m_ContactPairsMode`,
   `m_LayerCollisionMatrix`), 2D settings in `ProjectSettings/Physics2DSettings.asset`
   (`m_QueriesHitTriggers`, `m_QueriesStartInColliders`, `m_SimulationMode`,
   `m_LayerCollisionMatrix`). The matrix is a hex bitfield: read and change it with
   `Physics.GetIgnoreLayerCollision`/`IgnoreLayerCollision` (2D: the `Physics2D` versions)
   rather than editing the hex.
3. **Do physics in `FixedUpdate`.** Read input in `Update`, store intent, apply forces or set
   `linearVelocity` or call `MovePosition` in `FixedUpdate`. Both engines step after
   `FixedUpdate` by default.
4. **Move bodies through the physics API, not the Transform.** `AddForce`, `linearVelocity`,
   `MovePosition`. Writing `transform.position` on a dynamic body teleports it and skips
   collision resolution.
5. **Pick collision vs trigger.** A solid collider blocks and calls `OnCollisionEnter`
   (`OnCollisionEnter2D`); `isTrigger` passes through and calls `OnTriggerEnter`
   (`OnTriggerEnter2D`). At least one of the pair needs a rigidbody.
6. **Prune layer pairs** that never need to touch. A runtime `IgnoreLayerCollision` call is
   not saved; for a lasting change ask the user to untick the pair in Project Settings >
   Physics (or Physics 2D) > Layer Collision Matrix. The Unity CLI's `settings.physics set`
   does not cover the matrix (it sets gravity, solver iterations and bounce threshold only).
7. **Verify** with one of the checks below, then remove any temporary logging.

## Patterns

### 1. Force-based movement in `FixedUpdate` with a speed clamp (3D)

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class Mover : MonoBehaviour
{
    [SerializeField] private float accel = 30f, maxSpeed = 8f;
    private Rigidbody _rb;
    private Vector3 _input;   // set from Update / input system

    private void Awake() => _rb = GetComponent<Rigidbody>();

    private void FixedUpdate()
    {
        _rb.AddForce(_input * accel, ForceMode.Acceleration);     // mass-independent accel
        Vector3 flat = new(_rb.linearVelocity.x, 0, _rb.linearVelocity.z);
        if (flat.magnitude > maxSpeed)
        {
            flat = flat.normalized * maxSpeed;
            _rb.linearVelocity = new Vector3(flat.x, _rb.linearVelocity.y, flat.z);
        }
    }
}
```

`ForceMode`: `Force` and `Acceleration` are continuous (mass-scaled vs not); `Impulse` and
`VelocityChange` are instant (mass-scaled vs not; use them for jumps).

### 2. Ground check that ignores triggers (3D)

```csharp
[SerializeField] private LayerMask groundMask;   // only the Ground layer

private bool IsGrounded() =>
    Physics.Raycast(transform.position, Vector3.down, out RaycastHit _, 1.1f,
                    groundMask, QueryTriggerInteraction.Ignore);
```

### 3. Kinematic platform that carries resting bodies (3D)

```csharp
// isKinematic Rigidbody: MovePosition moves it through the solver, so bodies on top ride along.
private void FixedUpdate() =>
    _rb.MovePosition(_rb.position + Vector3.right * (2f * Time.fixedDeltaTime));
```

## 2D physics (Rigidbody2D)

Same rules, different types. The traps a 3D habit walks into:

| 3D | 2D equivalent | Difference that bites |
|---|---|---|
| `Rigidbody.isKinematic` | `Rigidbody2D.bodyType` (`Dynamic`, `Kinematic`, `Static`) | `Rigidbody2D.isKinematic` is obsolete; set `bodyType` |
| `OnCollisionEnter(Collision)` | `OnCollisionEnter2D(Collision2D)` | a 3D-named method on a 2D object never runs, with no error |
| `OnTriggerEnter(Collider)` | `OnTriggerEnter2D(Collider2D)` | same |
| `Physics.Raycast` → `bool` + `out RaycastHit` | `Physics2D.Raycast` → `RaycastHit2D` | test `if (hit)` or `hit.collider != null` |
| ray starting inside a collider misses it | `Physics2D.queriesStartInColliders` is on by default | a ground ray cast from the player's centre hits the player itself |
| `RaycastNonAlloc` | `Physics2D.Raycast(origin, dir, contactFilter, results, distance)` | the 2D `*NonAlloc` methods are deprecated in Unity 6 |
| `Vector3 angularVelocity` (rad/s) | `float angularVelocity` (degrees/s) | unit change |

For a kinematic 2D character, `Rigidbody2D.Slide` moves the body along surfaces with gravity
and slope limits, which saves writing your own cast-and-slide loop. Patterns for the ground
check with a `ContactFilter2D`, one-way platforms and `Slide` are in
`references/physics-2d.md`.

## Verify

Pick the first path that is available and say which one you used.

- **Unity CLI with a ready Editor** (`unity status --project-path <project>` reports
  `ready`): run `unity recompile --project-path <project>` for compile errors, then read the
  state back instead of eyeballing it, for example
  `unity command script eval --code 'return Physics2D.GetIgnoreLayerCollision(LayerMask.NameToLayer("Player"), LayerMask.NameToLayer("Enemy"));'`
  or a body's `bodyType`, `collisionDetectionMode` and `linearVelocity` after a few seconds of
  Play mode (`unity command editor.playmode start`). Commands change between CLI releases:
  find the current name with `unity command --query <word>` and its flags with `--help`.
- **PlayMode test, with or without the CLI:** build the case in code (a floor, a falling
  body, `yield return new WaitForSeconds(1f)`, assert the body rests above the floor or the
  callback count is 1). Run it with `unity test <project> --mode PlayMode`, or without the
  CLI in batch mode: `-batchmode -projectPath <project> -runTests -testPlatform PlayMode
  -testResults <file>` (no `-quit`; the test runner exits by itself). Read the NUnit XML, not
  just the exit code. Test-assembly setup is in `unity-csharp-scripting`.
- **Contact behavior.** Count entries per body across fixed steps. Record the resting
  height and residual velocity, then repeat from a higher drop. Visual checks can catch
  interpolation jitter even when the physics trace is stable.

## Gotchas

- **`OnCollisionEnter` never fires on a `CharacterController`.** `Move` bypasses the
  rigidbody system and reports through `OnControllerColliderHit`. Adding a Rigidbody does not
  fix it; the two are separate movement modes.
- **Trigger callbacks never fire.** One of the two colliders needs a rigidbody (2D: a
  `Rigidbody2D`, and `simulated` on), and both colliders must be enabled. Two static colliders
  never report.
- **No collision messages between two kinematic bodies, or kinematic vs static.** With the
  default 3D Contact Pairs Mode Unity only reports when one body is dynamic. Make one dynamic,
  use a trigger, or change Contact Pairs Mode. In 2D, turn on `useFullKinematicContacts` on
  the kinematic `Rigidbody2D`.
- **A ground or line-of-sight ray stops on a trigger volume.** Queries hit triggers by
  default in both engines. Pass `QueryTriggerInteraction.Ignore` (3D) or a `ContactFilter2D`
  with `useTriggers = false` (2D), or turn off Queries Hit Triggers.
- **2D ground check is always true.** The ray starts inside the player's own collider and
  `queriesStartInColliders` returns it. Exclude the player's layer from the mask, or start the
  ray just below the collider.
- **Obsolete warnings on `velocity`, `drag`, `angularDrag`.** Unity 6 renamed them
  `linearVelocity`, `linearDamping`, `angularDamping` in both 3D and 2D (2D also has
  `linearVelocityX`/`Y`). They still compile with warnings; `PhysicMaterial` →
  `PhysicsMaterial` is a hard error.
- **Setting `transform.position` on a dynamic body.** It teleports and skips collision. If
  you do write the Transform, queries see the old position until the next step; call
  `Physics.SyncTransforms()` (2D: `Physics2D.SyncTransforms()`) once before a same-frame query.
- **A resting body hangs in mid-air after its floor moves.** Sleeping bodies wake on
  collisions and forces, but a static collider moved by its Transform may not wake them. Call
  `WakeUp()`. A collider that moves every frame should get a kinematic rigidbody instead of
  staying static.
- **Fast objects pass through walls.** Raise Collision Detection from `Discrete`. 3D
  `Continuous` sweeps only against static colliders; `Continuous Dynamic` also against other
  continuous dynamic bodies; `Continuous Speculative` against everything and cheaper. 2D has
  `CollisionDetectionMode2D.Continuous`. For bullets, a cast along the path is often better.
- **A concave `MeshCollider` on a moving body.** Concave mesh colliders can only be static or
  kinematic, and two concave colliders never collide. Enable Convex or build a compound
  collider from primitives, and keep scale uniform.
- **Part of a compound body drifts away.** A compound collider has one rigidbody, on the root.
  An extra rigidbody on a child makes it a separate body.
- **Nothing moves, raycasts still hit.** `Time.timeScale = 0` stops the simulation; queries
  still read collider geometry. In 2D also check `Physics2D.simulationMode`: with `Script`,
  nothing moves until you call `Physics2D.Simulate`.

## References

- Read `references/physics-2d.md` when writing 2D movement, ground checks, one-way platforms
  or kinematic `Slide` controllers.
- Read `references/raycasting-and-joints.md` when you need 3D cast variants (`SphereCast`,
  `RaycastAll`, `OverlapSphere`, non-allocating buffers), `LayerMask` bit math or 3D joints.

## Related skills

- `physics-tuning`: engine-neutral feel, timestep, mass ratios, stability.
- `unity-csharp-scripting`: the `FixedUpdate`/`Update` split, test assemblies, the `.meta`
  checker.
- `unity-tilemap-2d`: tilemap colliders and composite colliders.
- `unity-navmesh`: agent movement that is not force-driven.

## Version notes

Last verified: 2026-11-30, against Unity 6000.3.29f1. On 2026-12-16 the APIs below were
checked again in the 6000.7.0f1 C# reference source: the renames, their obsolete states and
the Physics Core 2D namespace are the same in 6.7. No Unity Editor was run.

- Unity 6 renames (3D and 2D `velocity`/`drag`/`angularDrag`, `Rigidbody2D.isKinematic`,
  the 2D `*NonAlloc` queries, `Physics2D.OverlapCollider` → `Overlap`) are obsolete warnings
  with an API Updater path in 6.3; `PhysicMaterial` is an error. Source: Unity C# reference
  source at tag 6000.3.29f1, `Modules/Physics/ScriptBindings/*.deprecated.cs` and
  `Modules/Physics2D/ScriptBindings/Physics2D.deprecated.cs`
  (https://github.com/Unity-Technologies/UnityCsReference/tree/6000.3.29f1).
- Unity 6.3 also ships a separate low-level 2D API, `UnityEngine.LowLevelPhysics2D`
  (`PhysicsWorld`, `PhysicsBody`), with its own worlds; it is not the `Rigidbody2D` system.
  Unity 6.5 renamed it Physics Core 2D, namespace `Unity.U2D.Physics`. Use it only when the
  project already does (its scripts use `LowLevelPhysics2D` or `Unity.U2D.Physics`);
  `Rigidbody2D` advice does not affect those bodies.
- Unity CLI 1.1.0 (2026-11-25) and the `com.unity.pipeline` package
  1.0.1 (2026-11-19); command names can change between releases.
  https://docs.unity.com/en-us/unity-cli and
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html
- Manual: https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-physics2dsettings
  and Scripting API pages for `Rigidbody2D`, `Physics2D`, `Rigidbody`, `Physics`.


## Skill: `unity-scriptableobjects`
*Source: awesome-gamedev-agent-skills-main*

# Unity ScriptableObject Architecture

Use `ScriptableObject` assets in Unity 6.7 LTS (6000.7) and 6.3 LTS (6000.3) for shared data
and for decoupling systems: configuration, event channels and registries that live as project assets instead of
scene singletons. An SO asset is a YAML file you can read and check without the Editor.

## When to use

- Designer-editable config (weapon stats, level data), one value shared by unrelated
  systems, senders and listeners that should not reference each other, a live registry of
  active objects without scene scans.
- The project has `*.asset` files backed by `: ScriptableObject` classes.

**When not to use:** state that differs per GameObject belongs on a MonoBehaviour, since an SO
asset is shared by everyone who references it; saving progress → `save-systems`; plain data
that never needs to be an asset can be a `[System.Serializable]` class.

## Workflow

1. **Define the class** deriving from `ScriptableObject`, in a file with the same name, with
   `[CreateAssetMenu]` so designers can create instances.
2. **Create the assets.** Designers use the Assets > Create menu. From code, use an editor
   script (pattern 3) so Unity writes the `.asset` and its `.meta` with a valid GUID. Do not
   hand-write a new `.asset` file: the `m_Script` GUID must match the script's `.meta`.
3. **Reference, do not copy.** MonoBehaviours hold a `[SerializeField]` reference; every
   consumer sees the same data.
4. **Keep mutable runtime state out of serialized fields** (`[System.NonSerialized]`) and
   reset it when Play mode starts (pattern 2), because Play-mode edits to an asset persist in
   the Editor.
5. **Make sure builds include the asset.** Only assets referenced from a scene in the build,
   from another included asset, from a `Resources` folder or from Addressables ship in the
   player.
6. **Verify** with the checks below.

## Patterns

### 1. Config asset

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "WeaponData", menuName = "Game/Weapon Data")]
public class WeaponData : ScriptableObject
{
    public string displayName = "Pistol";
    public int damage = 10;
    public float fireRate = 0.25f;
    public GameObject projectilePrefab;
}
```

### 2. Shared runtime variable that resets on Play

```csharp
using UnityEngine;

[CreateAssetMenu(menuName = "Game/Float Variable")]
public class FloatVariable : ScriptableObject
{
    [SerializeField] private float initialValue;
    [System.NonSerialized] public float runtimeValue;   // never saved to the asset

    private void OnEnable()
    {
        runtimeValue = initialValue;
#if UNITY_EDITOR
        // With Reload Domain off, OnEnable does not run again on Play, so also reset there.
        UnityEditor.EditorApplication.playModeStateChanged -= ResetOnPlay;
        UnityEditor.EditorApplication.playModeStateChanged += ResetOnPlay;
#endif
    }

#if UNITY_EDITOR
    private void OnDisable() => UnityEditor.EditorApplication.playModeStateChanged -= ResetOnPlay;

    private void ResetOnPlay(UnityEditor.PlayModeStateChange change)
    {
        if (change == UnityEditor.PlayModeStateChange.ExitingEditMode) runtimeValue = initialValue;
    }
#endif
}
```

### 3. Create assets from editor code

Put this in an `Editor` folder. Run it from the menu, from the Unity CLI with
`unity command script eval --code 'WeaponAssets.CreateDefaults();'`, or in batch mode with
`-executeMethod WeaponAssets.CreateDefaults`.

```csharp
using UnityEditor;
using UnityEngine;

public static class WeaponAssets
{
    [MenuItem("Tools/Create Default Weapons")]
    public static void CreateDefaults()
    {
        if (!AssetDatabase.IsValidFolder("Assets/Data"))
            AssetDatabase.CreateFolder("Assets", "Data");

        var pistol = ScriptableObject.CreateInstance<WeaponData>();
        pistol.displayName = "Pistol";
        pistol.damage = 10;
        AssetDatabase.CreateAsset(pistol, "Assets/Data/Pistol.asset");   // writes .asset and .meta
        AssetDatabase.SaveAssets();
    }
}
```

To change an existing asset from editor code, load it with
`AssetDatabase.LoadAssetAtPath<WeaponData>(path)`, set the fields, call
`EditorUtility.SetDirty(asset)` and then `AssetDatabase.SaveAssets()`; without `SetDirty` the
change is lost on the next reload.

## Verify

- **No Editor needed:** an SO asset is YAML. Each `.asset` has a `MonoBehaviour:` document
  with `m_Script: {fileID: 11500000, guid: ..., type: 3}`, `m_Name`, and one line per
  serialized field (`damage: 10`). Grep the values, and run `unity-csharp-scripting`'s
  `check_unity_project.py` to confirm every `m_Script` GUID resolves to a script.
- **Unity CLI with a ready Editor:** read the loaded value back:
  `unity command script eval --code 'return AssetDatabase.LoadAssetAtPath<WeaponData>("Assets/Data/Pistol.asset").damage;'`
- **Tests:** an EditMode test can load the asset with `AssetDatabase.LoadAssetAtPath` and
  assert its values, or exercise an event channel with `ScriptableObject.CreateInstance`
  (setup in `unity-csharp-scripting`).
- **Play-mode reset.** On a test copy, record the serialized fields. Enter and leave
  Play mode twice, exercise the feature each time and compare with the starting values.
  Check for duplicate event delivery when domain reload is disabled.

## Gotchas

- **Values changed after leaving Play mode.** Play-mode edits to an SO asset persist in the
  Editor (not across launches of a build). Keep mutable state in `[NonSerialized]` fields and
  reset it.
- **The `OnEnable` reset stopped working.** With Reload Domain off (the default for new
  projects from Unity 6.6, and in 6.7 also for projects made with `-createProject` or from a
  script), loaded SOs are not recreated on Play, so `OnEnable` does not run. Also reset on
  `EditorApplication.playModeStateChanged` (pattern 2) or from a static
  `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` method.
- **Renaming a field wipes the data in every asset.** Add
  `[UnityEngine.Serialization.FormerlySerializedAs("oldName")]` when you rename.
- **"The associated script can not be loaded" on an asset.** The class name differs from the
  file name, the script has a compile error, or the script's `.meta` GUID changed.
- **Expecting per-object state.** Two enemies referencing one SO share its values. Keep
  current HP on the MonoBehaviour.
- **Missing in a build, fine in the Editor.** Nothing included in the build references the
  asset, so it was stripped. Reference it from a scene or a referenced asset, or load it
  through `Resources` or Addressables.
- **No `Update`.** SOs get `Awake`, `OnEnable`, `OnDisable`, `OnDestroy`, and in the Editor
  `OnValidate` and `Reset`; no frame callbacks.
- **Leaking `CreateInstance` objects.** Runtime-created instances are Unity objects; `Destroy`
  them when done.

## References

- Read `references/event-channels.md` when adding an event channel (a `GameEvent` SO with
  listeners, typed payloads) or a runtime set that replaces `FindObjectsByType` scans.

## Related skills

- `unity-csharp-scripting`: the MonoBehaviours that use these assets, tests and the `.meta`
  checker.
- `save-systems`: writing progress to disk.
- `card-game`, `rpg`, `survival-crafting`: genres built on SO data.

## Version notes

Last verified: 2026-11-11, against Unity 6000.3.28f1. On 2026-12-16 the Play mode default
was checked against the Unity 6.6 and 6.7 manuals and the 6000.7.0f1 release notes, and the
APIs named here against the 6000.7.0f1 C# reference source. No Unity Editor was run.

- Manual: "ScriptableObject" and "Enter Play mode with domain reload disabled"
  (https://docs.unity.com/en-us/engine/6000.3/manual), Scripting API `ScriptableObject`,
  `CreateAssetMenuAttribute`, `AssetDatabase.CreateAsset`, `EditorUtility.SetDirty`,
  `Serialization.FormerlySerializedAsAttribute`.
- `script eval` is a `com.unity.pipeline` command, checked against 1.0.1:
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html


## Skill: `unity-tilemap-2d`
*Source: awesome-gamedev-agent-skills-main*

# Unity 2D Tilemap

Author and script tile-based 2D levels in Unity 6.7 LTS (6000.7) and 6.3 LTS (6000.3) with
`Grid` and `Tilemap`, merged colliders and runtime painting, and check the result by reading
the map back.

> **Package note:** `Grid`, `Tilemap`, `Tile` and `TilemapCollider2D` are built in. The Tile
> Palette window and default brush come from the 2D Tilemap Editor package
> (`com.unity.2d.tilemap`, included in the 2D templates). Rule Tiles, Animated Tiles and the
> extra brushes (Random, Line, GameObject, Group) are in **2D Tilemap Extras**
> (`com.unity.2d.tilemap.extras`: the 10.0.x line for Unity 6.7, the 6.0.x line for 6.3).

## When to use

- Laying out a 2D level with tiles, a `Grid` with `Tilemap` children, collision for the map,
  auto-tiling with Rule Tiles, generating or editing tiles from script.
- Scenes contain a `Grid` with `Tilemap` children, or there are tile and palette `.asset`
  files.

**When not to use:** layout and pacing → `level-design`; noise, rooms and dungeon
generation that produce the tile data → `procedural-gen`; the character that walks on the
tiles → `unity-physics`; 3D grids have no skill here. If Unity's official
`create-tile-palette-or-rule-tiles` skill is installed and an Editor is connected, use it to
build palettes and Rule Tile assets; this skill owns runtime code and colliders.

## Workflow

1. **Gate on packages.** Before writing `RuleTile` or `AnimatedTile` code, confirm
   `com.unity.2d.tilemap.extras` is in `Packages/packages-lock.json`; ask before adding it.
2. **Set up the grid.** One `Grid` with one `Tilemap` (plus `TilemapRenderer`) per layer:
   background, ground, foreground. The `Grid`'s Cell Layout is Rectangle, Hexagon, Isometric
   or Isometric Z As Y. Give each `TilemapRenderer` an explicit Sorting Layer and Order.
3. **Make tiles.** Designers drag a sliced sprite sheet into the Tile Palette. From code, an
   editor script can create `Tile` assets from the sheet's sprites (pattern 3).
4. **Add collision to the solid layer.** `TilemapCollider2D`, plus a `CompositeCollider2D`
   (which adds a `Rigidbody2D`: set it to `Static`), and set the tilemap collider's Composite
   Operation to Merge. One merged shape is cheaper and has no seams.
5. **Edit at runtime in cell coordinates** (`Vector3Int`): `WorldToCell`, `SetTile`,
   `GetTile`, `SetTilesBlock`, then `RefreshTile` for the edited cells only.
6. **Verify** with the checks below.

## Patterns

### 1. Paint and query at runtime

```csharp
using UnityEngine;
using UnityEngine.Tilemaps;

public class TilePainter : MonoBehaviour
{
    [SerializeField] private Tilemap tilemap;
    [SerializeField] private TileBase groundTile;

    public void PaintAt(Vector3 worldPos) => tilemap.SetTile(tilemap.WorldToCell(worldPos), groundTile);

    public bool IsSolid(Vector3 worldPos) => tilemap.HasTile(tilemap.WorldToCell(worldPos));
}
```

### 2. Fill a region in one call

```csharp
// SetTilesBlock writes a whole BoundsInt at once: use it for generated rooms and floors.
public static void FillFloor(Tilemap map, TileBase tile, int width, int height)
{
    var bounds = new BoundsInt(0, 0, 0, width, height, 1);
    var tiles = new TileBase[width * height];
    for (int i = 0; i < tiles.Length; i++) tiles[i] = tile;
    map.SetTilesBlock(bounds, tiles);
}
```

`SetTile(cell, null)` erases a cell. `RefreshTile(cell)` re-evaluates that cell and its rule
neighbours; `RefreshAllTiles()` re-evaluates the whole map, so keep it for full regenerations.

### 3. Create Tile assets from a sliced sheet (editor code)

Put this in an `Editor` folder; run it from the menu, through
`unity command script eval --code 'TileAssets.FromSheet("Assets/Art/terrain.png", "Assets/Tiles");'`,
or with `-executeMethod` from a wrapper with no parameters.

```csharp
using System.Linq;
using UnityEditor;
using UnityEngine;
using UnityEngine.Tilemaps;

public static class TileAssets
{
    public static void FromSheet(string sheetPath, string outFolder)
    {
        if (!AssetDatabase.IsValidFolder(outFolder))   // e.g. "Assets/Tiles"; the parent must exist
        {
            int slash = outFolder.LastIndexOf('/');
            AssetDatabase.CreateFolder(outFolder.Substring(0, slash), outFolder.Substring(slash + 1));
        }

        foreach (Sprite sprite in AssetDatabase.LoadAllAssetsAtPath(sheetPath).OfType<Sprite>())
        {
            var tile = ScriptableObject.CreateInstance<Tile>();
            tile.sprite = sprite;
            AssetDatabase.CreateAsset(tile, $"{outFolder}/{sprite.name}.asset");
        }
        AssetDatabase.SaveAssets();
    }
}
```

The sheet must already be imported as Sprite (Multiple) and sliced; the slices are the sprite
sub-assets.

## Verify

- **No Editor needed:** the scene YAML holds the map. A `Tilemap:` document lists painted
  cells under `m_Tiles:` (`- first: {x: 0, y: 8, z: 0}`), and a `TilemapCollider2D` set to
  merge has `m_CompositeOperation: 1`. Grep these to confirm the layer has tiles and the
  collider merges.
- **Unity CLI with a ready Editor:**

  ```bash
  unity command script eval --code 'var t = GameObject.Find("Ground").GetComponent<UnityEngine.Tilemaps.Tilemap>(); t.CompressBounds(); return t.GetUsedTilesCount() + " tiles, bounds " + t.cellBounds;'
  unity command script eval --code 'var c = GameObject.Find("Ground").GetComponent<CompositeCollider2D>(); return "paths=" + c.pathCount;'
  ```

  A merged layer of one connected area should report a handful of paths, not one per tile.
  For Rule Tiles, paint a small block into a throwaway tilemap and read
  `GetSprite(cell)` for the corner, edge and centre cells.
- **No CLI:** a PlayMode or EditMode test can build a `Grid` and `Tilemap` in code, call
  `SetTilesBlock`, and assert `GetUsedTilesCount()` and `GetSprite` results (setup in
  `unity-csharp-scripting`).
- **Presentation.** Capture a slow pan across a tile and a chunk boundary at the target
  zoom. Compare stationary and moving frames for seams. Walk in front of and behind
  a tall tile to check sorting. A correct tile count cannot verify either effect.

## Gotchas

- **`RuleTile` type not found.** 2D Tilemap Extras is not installed or not resolved yet.
- **A collider per tile is slow and catches characters on seams.** Merge through a
  `CompositeCollider2D` with a static `Rigidbody2D` and Composite Operation = Merge.
- **No "Used By Composite" checkbox, or an obsolete warning on `usedByComposite`.** Unity 6
  replaced it with `Collider2D.compositeOperation`; `usedByComposite = true` becomes
  `CompositeOperation.Merge`.
- **Small gaps remain after merging.** Raise the Tilemap Collider 2D's Extrusion Factor so
  neighbouring shapes fall within the composite's Vertex Distance.
- **World and cell coordinates mixed up.** `SetTile`/`GetTile` take a `Vector3Int` cell.
  Convert with `WorldToCell`/`CellToWorld` (or `GetCellCenterWorld` for a tile's centre).
- **Tiles draw over or under sprites unexpectedly.** Set each `TilemapRenderer`'s Sorting
  Layer and Order in Layer explicitly; several tilemaps need explicit ordering.
- **Rule or animated tiles do not update after script edits.** Refresh the edited cells with
  `RefreshTile`; `RefreshAllTiles()` on a large map stalls.
- **`cellBounds` is larger than the painted area.** Bounds do not shrink when tiles are
  erased until you call `CompressBounds()`.
- **Paint lands on the wrong layer.** The Tile Palette paints into its Active Tilemap; check
  that dropdown, or set the tilemap reference explicitly in code.

## Related skills

- `level-design`: blockout, pacing and layout practice.
- `procedural-gen`: generating the tile data you feed to `SetTilesBlock`.
- `unity-physics`: `Rigidbody2D` movement and 2D queries against the merged collider.
- `platformer`, `roguelike`, `puzzle`: genres that combine this with movement and generation.

## Version notes

Last verified: 2026-11-30, against Unity 6000.3.29f1. On 2026-12-16 the APIs below were
checked again in the 6000.7.0f1 C# reference source (unchanged) and the package versions in
the Unity package registry. No Unity Editor was run.

- 2D Tilemap Extras 6.0.3 (2026-08-12) is the newest release of the 6.0.x line, which
  targets Unity 6000.3; 4.1.x targets 6000.0, 9.0.x targets 6000.6 and 10.0.x targets
  6000.7; Unity 6000.7.0f1 ships 10.0.2 (2026-11-11). Source: Unity package registry,
  https://packages.unity.com/com.unity.2d.tilemap.extras. Package manual:
  https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@6.0/manual/index.html
- `Collider2D.CompositeOperation` (`Merge = 1`), `usedByComposite` deprecation,
  `Tilemap.GetUsedTilesCount`, `CompressBounds`, `GetSprite` and
  `CompositeCollider2D.pathCount` were checked in the Unity C# reference source at tags
  6000.3.29f1 and 6000.7.0f1 (`Modules/Physics2D/`, `Modules/Tilemap/`).
- Manual: https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/reference/tilemap
- `script eval` is a `com.unity.pipeline` command, checked against 1.0.1:
  https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/index.html


## Skill: `unreal-behavior-trees`
*Source: awesome-gamedev-agent-skills-main*

# Unreal Behavior Trees, EQS and StateTree

Author NPC decision-making in UE5: a Behavior Tree reads a Blackboard, decorators gate
branches, services keep keys fresh, EQS picks locations or targets, and an AIController runs
it all. StateTree is the alternative for mode-based AI. Targets **UE 5.9**.

## When to use

- Creating or fixing `BT_`/`BB_` assets, decorators, services, custom `BTTask`/`BTService`/
  `BTDecorator` C++ nodes, or the AIController that runs the tree.
- Writing or debugging EQS queries (`EQS_` assets, Run EQS Query, the EQS Testing Pawn).
- Building AI with StateTree (`ST_` assets, `UStateTreeAIComponent`) or mixing it with a BT.

**When *not* to use:** writing your own behavior-tree or utility-AI runtime, outside Unreal's
assets → `ai-behavior-trees-utility-ai`. Choosing an AI architecture or engine-neutral
steering and pathfinding → `game-ai`. The pawn and controller classes themselves →
`unreal-cpp-gameplay`.

## Behavior Tree or StateTree?

Both ship in UE 5.9 and Behavior Trees are not deprecated. Default: **keep whatever the
project already uses**. For a new AI, pick StateTree when the behavior is a set of modes with
explicit transitions (patrol, alert, combat), and a Behavior Tree when it is a priority list
that must re-evaluate when Blackboard values change. They also combine: the BT task
`Run State Tree` (`UBTTask_RunStateTree`) runs a StateTree inside a branch, and StateTree has
its own Run Env Query task for EQS. StateTree on an AI needs the **StateTree** and
**GameplayStateTree** plugins and a `UStateTreeAIComponent` on the AIController, with an asset
that uses the StateTree AI Component schema. Ask before adding a second system beside the
first.

## Workflow

1. **Read the project first.** Check `EngineAssociation` in the `.uproject` (this skill targets
   5.9). List existing AI assets and classes so you extend them instead of duplicating:
   `find Content -name "BT_*" -o -name "BB_*" -o -name "EQS_*" -o -name "ST_*"` and
   `grep -rn "AAIController\|RunBehaviorTree\|UStateTreeAIComponent" Source`. C++ AI code needs
   `"AIModule"` in the module's `*.Build.cs`.
2. **Blackboard (`BB_`) first.** One typed key per fact the AI remembers (`TargetActor`,
   `LastKnownLocation`, `bIsInvestigating`). The tree references this asset.
3. **Run it from the controller.** The pawn's AIController calls `RunBehaviorTree(BT)` in
   `OnPossess`; that also initializes the Blackboard. Set the pawn's *Auto Possess AI* to
   "Placed in World or Spawned" and its *AI Controller Class*.
4. **Shape the tree.** Root Selector for priorities (combat, else investigate, else patrol);
   Sequences for steps that must all succeed. Put a Blackboard decorator on each priority
   branch and set **Observer Aborts** so a key change interrupts the running branch.
5. **Keep keys fresh with services** on the branch that needs them (perception, distance
   checks). A service ticks only while its branch is active.
6. **Use EQS for "where" and "which" questions** (cover point, nearest pickup): add a **Run EQS
   Query** task, set its Query Template and the Blackboard key that receives the best item, and
   pass parameters through Query Config.
7. **Write custom nodes in C++ only when the built-ins can't do it**; read the reference below.
8. **Check it (see Verify).**

## Patterns

### AIController that runs the tree (C++)

```cpp
void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);
    if (BehaviorTree)                  // UPROPERTY(EditAnywhere) TObjectPtr<UBehaviorTree>
    {
        RunBehaviorTree(BehaviorTree); // also initializes the Blackboard the BT references
    }
}

void AEnemyAIController::SetTarget(AActor* Target)
{
    if (UBlackboardComponent* BB = GetBlackboardComponent())
    {
        BB->SetValueAsObject(TEXT("TargetActor"), Target); // must match the BB key name
    }
}
// BB->ClearValue(TEXT("TargetActor")) drops the tree back to a lower-priority branch.
```

### A reactive priority tree

```text
ROOT
└── Selector
    ├── Sequence   [Blackboard: TargetActor Is Set, Observer Aborts: Both]
    │     ├── MoveTo (TargetActor)
    │     └── Attack
    ├── Sequence   [Blackboard: LastKnownLocation Is Set, Observer Aborts: Lower Priority]
    │     ├── MoveTo (LastKnownLocation)
    │     └── Wait 3s, then clear the key
    └── Sequence   (patrol)
          ├── Run EQS Query (EQS_NextPatrolPoint -> PatrolLocation)
          └── MoveTo (PatrolLocation)
```

`Both` on the combat branch means: start combat the moment `TargetActor` is set, and leave it
the moment it is cleared.

## Verify

Say which of these you actually ran; reading the assets is not a test.

1. **Compile** the module (Windows: `Engine/Build/BatchFiles/Build.bat <Project>Editor Win64
   Development -Project="<path>.uproject" -WaitMutex`; Linux and macOS use
   `Engine/Build/BatchFiles/Linux/Build.sh` or `Mac/Build.sh` with the matching platform) and
   fix every error and warning in your files.
2. **Validate assets:** `UnrealEditor-Cmd <Project>.uproject -run=DataValidation -unattended`
   runs the project's asset validators; fix every error it reports.
3. **Prove behavior with a functional test.** In a small test map, place the NPC, a target and
   a Functional Test actor whose test waits a few seconds and then checks the Blackboard key or
   the NPC's distance to the target before calling `FinishTest`. Run it headless and read the
   exit status and report:
   `UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTest Project.Functional Tests;Quit" -unattended -nullrhi -ReportExportPath="<dir>"`.
   Run `-ExecCmds="Automation List;Quit"` first if the test path is unclear. The **Functional
   Testing Editor** plugin must be enabled. If the map won't run without a renderer, swap
   `-nullrhi` for `-RenderOffscreen` (needs a GPU).
4. **Trace a decision.** With a connected editor, start PIE and inspect the Gameplay
   Debugger (apostrophe key) or Behavior Tree editor. Move the target out of sight
   and back. Compare the active branch and Blackboard before and after. Inspect EQS
   results in the Visual Logger. Report any checks that need editor access.
5. **Optional:** if Epic's `unreal-mcp` skill is installed and the editor's MCP server is
   running, you can inspect the BT and StateTree assets live through it. The checks above do
   not need it.

## Gotchas

- **AI never starts:** the pawn isn't possessed by your AIController (Auto Possess AI, AI
  Controller Class), or `RunBehaviorTree` never ran.
- **`MoveTo` fails instantly:** no navmesh (add a Nav Mesh Bounds Volume and rebuild paths), or
  the goal is off the navmesh.
- **The tree ignores a key change:** the decorator's Observer Aborts is `None`. `Self` aborts
  its own branch when the condition fails, `Lower Priority` lets it interrupt branches to its
  right, `Both` does both.
- **A task hangs the tree:** it returned `InProgress` and never called `FinishLatentTask`, or
  its abort path never finishes.
- **Bugs appear only with several NPCs:** a custom task keeps run state in member variables.
  Non-instanced nodes are shared by every AI using the asset; keep per-AI state in node memory.
- **Blackboard key typo:** `SetValueAsObject("Taget", ...)` does nothing, silently. Use a
  `FBlackboardKeySelector` or one shared constant for the key name.
- **Sequence vs Selector swapped:** Sequence stops at the first failure (AND), Selector stops
  at the first success (OR).
- **EQS returns odd results:** only the left-most generator connected to the root runs. Debug
  with an EQS Testing Pawn in the level before blaming the tree.
- **EQS missing on clients:** EQS is server-side AI. In 5.8 a query asset can be stripped from
  client builds (`bStripFromClientBuilds`), so client code must not run it.
- **StateTree edits don't show in PIE:** the tree is out of date. 5.8 marks out-of-date
  StateTrees in the editor; recompile the asset before testing.

## References

- Read `references/custom-bttask.md` before writing a C++ `UBTTaskNode`: instant and latent
  tasks, per-AI node memory, `AbortTask`, typed Blackboard access, key selectors, and the base
  classes for custom services and decorators.
- Epic docs: [Behavior Trees](https://dev.epicgames.com/documentation/unreal-engine/behavior-trees-in-unreal-engine),
  [EQS user guide](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-user-guide-in-unreal-engine),
  [StateTree](https://dev.epicgames.com/documentation/unreal-engine/state-tree-in-unreal-engine),
  [Functional Testing](https://dev.epicgames.com/documentation/unreal-engine/functional-testing-in-unreal-engine).

## Related skills

- `ai-behavior-trees-utility-ai`: hand-written BT and utility AI runtimes, any engine.
- `game-ai`: choosing FSM, BT, steering or pathfinding.
- `unreal-cpp-gameplay`: the AIController and pawn classes, module setup.
- `fps-shooter`, `tower-defense`: genres that compose enemy AI.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- In UE 5.9, StateTree exposes state and task completion status and whether a
  task counts toward state completion. Check a stalled task against those values.
  A forced transition skips entry conditions. Test normal entry separately.
  Global evaluators and tasks retain data across root-to-root transitions.
- UE 5.8 added StateTree starting states, out-of-date tracking, queued compilation
  and `UEnvQuery.bStripFromClientBuilds`.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [GameplayStateTreeModule API](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayStateTreeModule?application_version=5.8),
  [Run Automation Tests](https://dev.epicgames.com/documentation/unreal-engine/run-automation-tests-in-unreal-engine).


## Skill: `unreal-blueprints`
*Source: awesome-gamedev-agent-skills-main*

# Unreal Blueprints

Structure UE5 gameplay in Blueprints: put logic in the right graph, expose data cleanly, and
connect Blueprints without a web of hard references. Targets **UE 5.9**.

## When to use

- Authoring a Blueprint Class, wiring the Event Graph, using the Construction Script, adding
  variables, functions, macros or Event Dispatchers.
- Choosing how two Blueprints communicate, or untangling slow loads caused by casts.
- Diagnosing Blueprint compile errors and runtime "Accessed None" errors.

**When *not* to use:** hot loops, large data, or code that needs diffs and unit tests →
`unreal-cpp-gameplay`. Input assets and bindings → `unreal-enhanced-input`. AI decisions →
`unreal-behavior-trees`.

## Workflow

1. **Read the project.** Check `EngineAssociation` in the `.uproject`, and whether a `Source/`
   folder exists (C++ base classes may already provide what the Blueprint needs). Blueprints are
   binary `.uasset` files. Use an available editor connection, such as Epic’s
   `unreal-mcp`, for operations it supports. Inspect the existing graph, make
   the smallest change and run Compile and PIE. If no editor tools can apply the
   change, supply a precise node-by-node recipe and state which checks are pending.
2. **Pick the container.** Reusable behavior goes in a Blueprint Class (Actor, Pawn, Character
   or Actor Component). The Level Blueprint is only for one-off level scripting, because
   nothing else can reach it.
3. **Construction Script for setup, BeginPlay for gameplay.** The Construction Script reruns
   whenever the actor is placed, moved or edited in the editor, so it must be repeatable and
   must not spawn gameplay actors or start timers.
4. **Prefer events to Tick.** Overlaps, timers (`Set Timer by Event`), Timelines and Event
   Dispatchers instead of polling every frame.
5. **Choose communication by coupling.** Default: an Interface call for "do this to whatever I
   hit" and an Event Dispatcher for "tell anyone who cares". Cast only to a class the caller
   already depends on, because the cast loads that class with the caller.
6. **Expose data deliberately.** Instance Editable for per-instance values, Expose on Spawn for
   values set by `Spawn Actor`, categories for anything designers touch. Getters with no side
   effects can be Pure.
7. **Check it (see Verify).**

## Patterns

### Event-driven door (no Tick)

```text
BeginPlay
  -> Bind Event to OnComponentBeginOverlap (TriggerBox)  [custom event OnEnterZone]

OnEnterZone (Other Actor)
  -> Does Object Implement Interface (BPI_CanOpenDoors)?
       True -> Play Timeline 'DoorOpen' -> Set Relative Rotation (Lerp 0..90 by Alpha)
```

### Interface call (decoupled)

```text
// BPI_Interactable: function Interact(Instigator: Actor)
// BP_Door, BP_Chest: Class Settings -> Implemented Interfaces -> BPI_Interactable
Player Use pressed -> Line Trace -> Hit Actor -> Interact (Message) [Target = Hit Actor]
// The Message node does nothing on actors that don't implement it, so no Cast is needed.
```

### Dispatcher broadcast (one to many)

```text
BP_Player: Event Dispatcher OnHealthChanged(NewHealth: float)
ApplyDamage -> Set Health -> Call OnHealthChanged(Health)
WBP_HUD Construct -> Get Player Pawn -> Cast To BP_Player -> Bind Event to OnHealthChanged
```

## Verify

Say which of these you ran; describing a graph is not a test.

1. **Compile every Blueprint headless:**
   `UnrealEditor-Cmd <Project>.uproject -run=CompileAllBlueprints -unattended -nullrhi`
   (`UnrealEditor-Cmd.exe` on Windows). Read the summary at the end of the log and every
   `Error` or `Warning` line that names your assets; don't rely on the exit code alone.
2. **Validate assets:** `UnrealEditor-Cmd <Project>.uproject -run=DataValidation -unattended`.
3. **Behavior:** if the project has functional tests or automation tests for this feature, run
   `UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTest <Filter>;Quit" -unattended -nullrhi -ReportExportPath="<dir>"`
   and confirm that the intended test ran. Use a fresh report directory. For a new
   path without tests, run PIE with a breakpoint (F9) on the node in question. Compare
   the Watch values on both branches, or use temporary branch logging. Keep compile
   status separate from what actually ran.
4. **Optional:** with Epic's `unreal-mcp` connected, compile the edited Blueprint and read its
   messages through the Blueprints toolset.

## Gotchas

- **Slow loads and huge memory from a small Blueprint:** chains of `Cast To` and hard object
  references pull whole asset trees in with it. Use the Reference Viewer (or Size Map) to see
  what loads, then switch to Interfaces, Dispatchers or soft references.
- **"Accessed None" at runtime:** a reference variable was never set, or the actor it pointed
  to was destroyed. Guard with `Is Valid` where the target can legitimately vanish.
- **Variable missing on the placed instance:** Instance Editable is off; for `Spawn Actor`
  pins also tick Expose on Spawn.
- **Construction Script side effects in the editor:** it runs on every edit, so spawned actors
  pile up and timers misbehave. Move gameplay init to BeginPlay.
- **Interface call does nothing:** the target does not implement it, or you called the
  non-Message version on the wrong type.
- **Dispatcher listener fires after it was destroyed or hidden:** unbind on EndPlay or Destruct.
- **Local variable picks up an unrelated default:** it shares a name with a member variable.
  5.8 refuses such names for new locals, but older Blueprints keep the collision until you
  rename one of them.
- **Blueprint Nativization is gone in UE5:** move hot logic to C++ instead.

## References

- Read `references/communication.md` when choosing between Cast, Interface and Event
  Dispatcher, or when wiring and unbinding a dispatcher and handling soft references.
- Epic docs: [Blueprints Visual Scripting](https://dev.epicgames.com/documentation/unreal-engine/overview-of-blueprints-visual-scripting-in-unreal-engine).

## Related skills

- `unreal-cpp-gameplay`: C++ base classes for Blueprints and when to move logic to C++.
- `unreal-enhanced-input`: input events that feed these graphs.
- `unreal-behavior-trees`: AI decisions that Blueprints trigger.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- 5.9 exposes the reason a widget received focus to Blueprints. When a menu
  steals gamepad input, inspect the focus cause on entry and return before
  adding per-frame focus calls. Check the owning local player on split screen.
- From 5.8, new locals cannot reuse a member variable’s name. Rename existing
  collisions by hand.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [Epic unreal-mcp plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin).


## Skill: `unreal-cpp-gameplay`
*Source: awesome-gamedev-agent-skills-main*

# Unreal C++ Gameplay

Write UE5 gameplay C++ that compiles the first time, survives garbage collection and is
testable from a terminal. Targets **UE 5.9**.

## When to use

- Creating or fixing C++ gameplay classes (`AActor`, `APawn`, `ACharacter`, `AGameModeBase`,
  `UActorComponent`), reflection macros, or a module's `*.Build.cs`.
- Diagnosing compile, UHT, linker or Live Coding problems, and crashes from freed `UObject`s.
- Writing C++ automation tests and running them headless.

**When *not* to use:** designer-facing visual logic → `unreal-blueprints`. Input assets and
bindings → `unreal-enhanced-input`. Behavior Trees and EQS → `unreal-behavior-trees`. Cooking
and packaging → `unreal-packaging`. Building Unreal Engine itself from source is not covered;
follow Epic's source-build instructions for the engine's GitHub repository.

## Workflow

1. **Read the project.** `EngineAssociation` in the `.uproject` gives the engine version; the
   `Modules` list and `Source/<Module>/<Module>.Build.cs` give module names and dependencies;
   existing base classes in `Source/` tell you what to extend. Match the existing API macro
   (`MYGAME_API`) and folder layout (`Public/`, `Private/`).
2. **Declare reflected types correctly.** The prefix matches the base (`A` actors, `U` other
   `UObject`s and components, `F` structs, `E` enums, `I` interfaces). `GENERATED_BODY()` is
   the first line in the body and `#include "Name.generated.h"` is the last include.
3. **Make every `UObject` pointer GC-visible.** Members that hold a `UObject` are
   `UPROPERTY()` with `TObjectPtr<T>`; non-owning references are `TWeakObjectPtr<T>`. This is
   the most common source of random crashes.
4. **Create default components in the constructor** with `CreateDefaultSubobject`, attach with
   `SetupAttachment`, and set `RootComponent`. Runtime components use `NewObject` plus
   `RegisterComponent`.
5. **Put logic where the framework expects it.** Rules and default classes in the GameMode
   (server only), per-player state in PlayerState, input and UI ownership in the
   PlayerController, the body in the Pawn or Character, reusable behavior in components.
6. **Add module dependencies** to `PublicDependencyModuleNames` (or `Private...` when only the
   `.cpp` files use them) whenever you include another module's headers, for example
   `EnhancedInput`, `AIModule`, `Niagara`, `UMG`.
7. **Build and test from the command line (see Verify).** Use Live Coding (Ctrl+Alt+F11) only
   for function-body edits while the editor is open.

## Patterns

### Reflected actor with a GC-safe component

```cpp
// Pickup.h
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "Pickup.generated.h"            // last include

UCLASS()
class MYGAME_API APickup : public AActor
{
    GENERATED_BODY()
public:
    APickup();

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Pickup")
    int32 ScoreValue = 10;

    UFUNCTION(BlueprintCallable, Category = "Pickup")
    void Collect();

protected:
    UPROPERTY(VisibleAnywhere)
    TObjectPtr<UStaticMeshComponent> Mesh;  // UPROPERTY keeps it alive and visible to the editor
};
```

### A C++ automation test

```cpp
// Source/MyGame/Private/Tests/ScoreTests.cpp
#include "Misc/AutomationTest.h"

#if WITH_DEV_AUTOMATION_TESTS
IMPLEMENT_SIMPLE_AUTOMATION_TEST(FScoreAddsTest, "MyGame.Score.Adds",
    EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)

bool FScoreAddsTest::RunTest(const FString& Parameters)
{
    FScoreBoard Board;                       // plain logic: no world needed
    Board.Add(10);
    TestEqual(TEXT("score after one add"), Board.Total(), 10);
    return true;                             // failed Test* calls still mark the test failed
}
#endif
```

Keep testable rules in plain structs or functions so most tests need no world; use functional
tests in a test map for behavior that needs actors.

## Verify

Say which of these you ran and paste the relevant result lines; "it should compile" is not a
check.

1. **Compile the editor target with the editor closed:**
   `Engine/Build/BatchFiles/Build.bat <Project>Editor Win64 Development -Project="<abs path>.uproject" -WaitMutex`
   (Linux: `Engine/Build/BatchFiles/Linux/Build.sh <Project>Editor Linux Development ...`;
   macOS: `Engine/Build/BatchFiles/Mac/Build.sh <Project>Editor Mac Development ...`). Fix
   every error and every warning in files you touched.
2. **Run the tests headless:**
   `UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTest MyGame;Quit" -unattended -nullrhi -nosplash -ReportExportPath="<dir>"`.
   `RunTest` takes a full name, a dotted prefix, `Test1+Test2`, or `Group:<name>`. Read the
   JSON report or the `Test Completed` lines in the log, and confirm the expected tests ran: a
   wrong filter runs nothing and still looks clean.
3. **Check integration.** Inspect the reflected class and its properties in a connected
   editor. Run PIE or a test map and match the log category to the expected transition.
   State what still needs editor or target platform testing.
4. **Optional:** with Epic's `unreal-mcp` skill connected to a running editor, its testing
   toolset can discover and run automation tests and return detailed results.

## Gotchas

- **"Cannot open include file ...generated.h" or UHT errors:** the generated include isn't
  last, `GENERATED_BODY()` is missing, or the file was added while the editor ran and project
  files weren't regenerated.
- **Unresolved external symbol:** the module that defines the symbol isn't in `Build.cs`.
  Find the header's path under `Engine/Source/` or `Engine/Plugins/` to get the module name.
- **Random crash on a pointer that "was valid":** a raw `UObject*` member without `UPROPERTY`,
  or a container of them, so GC freed the object. `IsValid()` on a dangling raw pointer does
  not save you.
- **Live Coding after header changes:** new `UPROPERTY`s or functions rely on Object
  Reinstancing, which is on by default but less reliable; pointers cached to reinstanced
  objects go stale. If the editor or Blueprints misbehave afterwards, close the editor and do a
  full build.
- **Building from the IDE or command line while the editor runs:** with Live Coding active the
  build is refused or fights the editor's loaded modules. Close the editor first, or compile
  through Live Coding.
- **`CreateDefaultSubobject` outside the constructor:** asserts. At runtime use `NewObject` and
  `RegisterComponent`, otherwise the component never ticks or renders.
- **Overrides that skip `Super::`** (`BeginPlay`, `Tick`, `EndPlay`,
  `GetLifetimeReplicatedProps`) silently skip engine setup.
- **GameMode logic on a client:** the GameMode exists only on the server. Use GameState or
  PlayerState for data clients must see.

## References

- Read `references/components-and-gc.md` when creating or attaching components at runtime,
  choosing between `TObjectPtr`, `TWeakObjectPtr`, `TStrongObjectPtr` and `FGCObject`, adding
  `USTRUCT`/`UENUM` data, or replicating a property with `OnRep_`.
- Epic docs: [Gameplay Framework](https://dev.epicgames.com/documentation/unreal-engine/gameplay-framework-in-unreal-engine),
  [Write C++ Tests](https://dev.epicgames.com/documentation/unreal-engine/write-cplusplus-tests-in-unreal-engine),
  [Run Automation Tests](https://dev.epicgames.com/documentation/unreal-engine/run-automation-tests-in-unreal-engine).

## Related skills

- `unreal-blueprints`: exposing C++ to designers.
- `unreal-enhanced-input`: binding input in a C++ Pawn or Character.
- `unreal-behavior-trees`: AIControllers and custom BT nodes.
- `unreal-packaging`: cooking and shipping the build.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- On Windows use Visual Studio 2022 17.14+ (2026 recommended), MSVC 14.38+
  (14.50 recommended), Windows SDK 10.0.22621.0+ (10.0.26100.0 default).
  VS 2026 uses .NET 10. Linux uses Clang 20.1.8. On macOS use Xcode 16+,
  or 26.1.1 for Mac App Store builds. Check platform-specific requirements before
  updating an existing build machine.
- The `bNoStaticDestructors` build option requires LLVM 20.1 or newer. A Clang
  toolchain can meet the general minimum yet be rejected for this option.
- Since 5.8.4 the editor recognizes Visual Studio 2026 `.slnx` solutions and opens
  them in preference to a `.sln`.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes, Platform SDK Upgrades](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [5.8.4 hotfix announcement](https://forums.unrealengine.com/t/5-8-4-hotfix-released/2842775)
  and [5.8.4 summary](https://www.digitaldeveloper.io/releases/unreal-engine/5-8-4),
  [Write C++ Tests](https://dev.epicgames.com/documentation/unreal-engine/write-cplusplus-tests-in-unreal-engine).


## Skill: `unreal-enhanced-input`
*Source: awesome-gamedev-agent-skills-main*

# Unreal Enhanced Input

Wire UE5 player input with data assets: Input Actions say *what* the player wants, Mapping
Contexts say *which keys* produce it, modifiers shape the value and triggers decide *when* it
fires. Targets **UE 5.9**, where Enhanced Input is the default and legacy axis/action mappings
are deprecated.

## When to use

- Adding or fixing movement, look, jump or fire input; creating `IA_`/`IMC_` assets; applying
  modifiers and triggers; adding or swapping mapping contexts at runtime.
- Binding actions in C++ (`UEnhancedInputComponent::BindAction`) or Blueprint event nodes.
- Building a key-rebinding menu with Enhanced Input User Settings.

**When *not* to use:** engine-neutral input architecture, buffering and rebinding policy →
`input-systems`. The Pawn or Character class and module setup → `unreal-cpp-gameplay`.
Coyote time and jump buffering → `platformer`.

## Workflow

1. **Read the project.** Check `EngineAssociation`, find existing `IA_*`/`IMC_*` assets, and
   `grep -rn "AddMappingContext\|BindAction\|InputComponent" Source` to see where input is
   already set up. Extend that path rather than adding a second one. C++ binding needs
   `"EnhancedInput"` in the module's `*.Build.cs`.
2. **One Input Action per intent** with the right Value Type: `Digital (bool)` for buttons,
   `Axis1D (float)` for triggers or throttle, `Axis2D (Vector2D)` for move and look.
3. **Map keys in an IMC.** For WASD into one Axis2D action: W plain, S with Negate, D plain,
   A with Negate, and Swizzle Input Axis Values on W and S so they drive Y. Add Dead Zone on
   sticks. Triggers (Pressed, Released, Hold, Tap) go on the action or on one mapping.
4. **Add the context for the local player** through `UEnhancedInputLocalPlayerSubsystem::
   AddMappingContext(IMC, Priority)` at a point where the pawn is possessed on the owning
   client: `PawnClientRestart` on the pawn, or the PlayerController.
5. **Bind by trigger event.** `Triggered` for continuous values (move, look), `Started` and
   `Completed` for press and release (jump). Read the value with the `Get<T>()` that matches
   the Value Type.
6. **Remapping:** enable User Settings and give each remappable mapping a Player Mappable Key
   Settings name; details in the reference.
7. **Check it (see Verify).**

## Patterns

### Add the context and bind (C++ Character)

```cpp
void AMyCharacter::PawnClientRestart()
{
    Super::PawnClientRestart();               // runs on the owning client after possession
    if (APlayerController* PC = Cast<APlayerController>(GetController()))
        if (ULocalPlayer* LP = PC->GetLocalPlayer())
            if (auto* Subsystem = LP->GetSubsystem<UEnhancedInputLocalPlayerSubsystem>())
                Subsystem->AddMappingContext(DefaultMappingContext, /*Priority*/ 0);
}

void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
    // Don't name the parameter InputComponent: that shadows AActor::InputComponent.
    if (auto* EIC = Cast<UEnhancedInputComponent>(PlayerInputComponent))
    {
        EIC->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AMyCharacter::Move);
        EIC->BindAction(JumpAction, ETriggerEvent::Started,   this, &ACharacter::Jump);
        EIC->BindAction(JumpAction, ETriggerEvent::Completed, this, &ACharacter::StopJumping);
    }
}

void AMyCharacter::Move(const FInputActionValue& Value)
{
    const FVector2D Axis = Value.Get<FVector2D>();   // IA_Move is Axis2D
    AddMovementInput(GetActorForwardVector(), Axis.Y);
    AddMovementInput(GetActorRightVector(),   Axis.X);
}
```

### Blueprint equivalent

```text
Event Possessed (or the PlayerController's BeginPlay)
  -> Get Controller -> Cast To PlayerController -> Get Local Player
  -> Enhanced Input Local Player Subsystem -> Add Mapping Context (IMC_Default, 0)
EnhancedInputAction IA_Move (Triggered) -> Action Value X/Y -> Add Movement Input
```

## Verify

Say which of these you ran.

1. **Compile** the module (`Build.bat`/`Build.sh` as in `unreal-cpp-gameplay`) and fix errors;
   a missing `EnhancedInput` dependency shows up here as unresolved symbols.
2. **Validate assets:** `UnrealEditor-Cmd <Project>.uproject -run=DataValidation -unattended`.
3. **Regression test (optional but cheap once written):** a functional test in a test map can
   inject an action with the subsystem's input injection functions (for example
   `InjectInputForAction`) and assert the pawn moved. Run it with
   `UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTest Project.Functional Tests;Quit" -unattended -nullrhi -ReportExportPath="<dir>"`
   (swap `-nullrhi` for `-RenderOffscreen` if the map needs a renderer).
4. **Test the binding itself.** Injecting an action skips its physical mapping. In PIE
   use `showdebug enhancedinput` to inspect active contexts, priorities and values.
   Try a press and release, then remove and re-add the context. Verify one response per
   intended event. Repeat in the owning client's window for multiplayer bugs. State
   which devices or bindings still need a physical check.

## Gotchas

- **No input at all:** the context was never added, it was added before the pawn had a local
  player, or a UI-only input mode is set (`SetInputMode` with UI only).
- **Works in single player, dead on a client or after respawn:** the context was added in
  `BeginPlay` before possession, so `GetController()` was null. Add it in `PawnClientRestart`
  or the PlayerController.
- **`Get<FVector2D>()` is always zero:** the action's Value Type isn't Axis2D.
- **Fires every frame:** `Triggered` repeats while held with the default Down trigger; use
  `Started`/`Completed`, or a Pressed or Tap trigger.
- **A key works in one mode and not another:** a higher-priority context maps the same key and
  consumes it. Adjust priorities or `RemoveMappingContext` when leaving the mode.
- **Combo trigger corrupts or misfires:** it is deprecated in 5.8 as unreliable. Build combos
  with your own sequence logic on `Started` events.
- **Boolean action bound to touch stays true after release (before 5.8):** touch keys carry
  the screen position as their value, and older versions evaluated that instead of the pressed
  state. 5.8 fixed it; on older engines bind touch to `Started`/`Completed`.
- **Rebinding edits the IMC asset:** that changes the default for everyone and isn't saved per
  player. Use User Settings (see the reference).

## References

- Read `references/cpp-setup.md` for a complete third-person Character (header, source,
  Build.cs, the IMC asset checklist) and the runtime rebinding steps with
  `UEnhancedInputUserSettings`.
- Epic docs: [Enhanced Input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine),
  [Input Overview](https://dev.epicgames.com/documentation/unreal-engine/input-overview-in-unreal-engine).

## Related skills

- `input-systems`: engine-neutral input design and rebinding policy.
- `unreal-cpp-gameplay`: the Character, PlayerController and module setup.
- `game-ui-ux` with `unreal-blueprints`: menus that use these actions.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- In 5.9, Common UI activatable widgets can change active Enhanced Input modes.
  When input disappears after a menu, log focus and mappings before opening it,
  while it owns focus and after closing it twice. Check whether the controller
  still receives menu-mode input before adding another mapping context.
- 5.8 unified Common UI with Enhanced Input, deprecated Combo and fixed boolean
  touch actions. Triggers and modifiers retain state across mapping rebuilds.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [Enhanced Input docs, debug commands and injecting input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine).


## Skill: `unreal-niagara`
*Source: awesome-gamedev-agent-skills-main*

# Unreal Niagara VFX

Build UE5 effects that gameplay can spawn, drive and clean up, and that keep rendering where
the camera actually looks. Targets **UE 5.9**. Niagara replaced Cascade, which is deprecated.

## When to use

- Creating or editing Niagara Systems (`NS_`) and Emitters (`NE_`), module order, User
  parameters, renderers, bounds and scalability.
- Spawning, attaching, parameterizing, pooling or stopping effects from C++ or Blueprints.
- Debugging effects that don't appear, cull wrongly, leak or cost too much.

**When *not* to use:** Unity VFX Graph or particles in other engines are not covered here.
Material and shader logic → `shader-programming`. Juice such as screen shake and hit-stop →
`game-feel`. Audio for the effect → `audio-design`.

## Workflow

1. **Read the project.** Check `EngineAssociation`, list existing `NS_*`/`NE_*` assets and
   emitter templates, and grep `Source` for `UNiagaraComponent` to find the spawn path already
   in use. C++ access needs `"Niagara"` in the module's `*.Build.cs`; without it the includes
   compile and the link fails.
2. **Expose what gameplay changes as User parameters.** Only the `User` namespace can be set
   from Blueprint or C++; `System`, `Emitter` and `Particle` values are internal to the sim.
3. **Order modules deliberately.** Modules run top to bottom in each stage, so a force placed
   before the module that initializes velocity acts on zero.
4. **Pick the sim target.** Default to CPU for small counts and anything gameplay reacts to
   (events, collision callbacks); use GPU for large counts of purely visual particles, and give
   GPU emitters fixed bounds.
5. **Spawn from gameplay, never from the Construction Script.**
   `UNiagaraFunctionLibrary::SpawnSystemAtLocation` for world-space one-shots,
   `SpawnSystemAttached` for effects that follow a component or socket. For frequent one-shots
   (impacts, footsteps) pass a pooling method instead of creating a component each time.
6. **Own the lifetime.** One-shots use a non-looping system with auto-destroy or auto-release;
   looping effects keep the returned component and call `Deactivate()` when done.
7. **Check it (see Verify).**

## Patterns

### One-shot impact (pooled) and a driven looping effect

```cpp
#include "NiagaraFunctionLibrary.h"
#include "NiagaraComponent.h"

void AProjectile::SpawnImpact(const FVector& Location, const FRotator& Rotation)
{
    // ImpactSystem: UPROPERTY(EditAnywhere) TObjectPtr<UNiagaraSystem>, non-looping.
    UNiagaraFunctionLibrary::SpawnSystemAtLocation(
        GetWorld(), ImpactSystem, Location, Rotation, FVector(1.f),
        /*bAutoDestroy*/ true, /*bAutoActivate*/ true, ENCPoolMethod::AutoRelease);
    // With AutoRelease the component goes back to the pool when it finishes:
    // don't keep the returned pointer.
}

void ATorch::BeginPlay()
{
    Super::BeginPlay();
    Fire = UNiagaraFunctionLibrary::SpawnSystemAttached(   // Fire: UPROPERTY TObjectPtr<UNiagaraComponent>
        FireSystem, RootComponent, NAME_None, FVector::ZeroVector, FRotator::ZeroRotator,
        EAttachLocation::KeepRelativeOffset, /*bAutoDestroy*/ false);
    if (Fire)                                              // null on servers or when pre-culled
    {
        Fire->SetVariableFloat(TEXT("SpawnRate"), 250.f);  // the User.SpawnRate parameter
        Fire->SetVariableLinearColor(TEXT("FireColor"), FLinearColor::Red);
    }
}
```

Blueprint uses the same nodes: Spawn System at Location or Spawn System Attached, then Set
Niagara Variable (Float, LinearColor and so on) on the returned component.

## Verify

Say which of these you ran.

1. **Compile** the module (`Build.bat`/`Build.sh` as in `unreal-cpp-gameplay`).
2. **Validate assets:** `UnrealEditor-Cmd <Project>.uproject -run=DataValidation -unattended`
   and fix errors in the systems you touched.
3. **Functional test for gameplay-spawned effects:** spawn the system in a test map, assert the
   returned component is valid and active, then (for a one-shot) that it has finished after its
   lifetime. Niagara needs a renderer, so run it with `-RenderOffscreen` rather than `-nullrhi`:
   `UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTest Project.Functional Tests;Quit" -unattended -RenderOffscreen -ReportExportPath="<dir>"`.
4. **Check in motion.** In PIE, use Tools > Debug > Niagara Debugger, or
   `fx.Niagara.Debug.Hud Enabled=1`. Move the origin off screen while the particles
   remain visible to reveal bad bounds. Compare `fx.Niagara.DumpComponents` before
   repeated activations and after all particles expire. Check `stat Niagara` for cost.
   Report what you could observe and which checks still need a renderer.
5. **Optional:** Epic's `unreal-mcp` skill can author and inspect Niagara systems in a running
   editor when it is installed; the checks above do not need it.

## Gotchas

- **Setting a parameter does nothing:** it isn't in the `User` namespace, or the name passed to
  `SetVariable*` doesn't match it exactly.
- **Crash on the returned component:** spawn functions return `nullptr` when there is no system
  asset, on a dedicated server, or when scalability pre-culls the effect. Null-check before use.
- **Effect vanishes when its origin leaves the screen:** bounds are too small or dynamic bounds
  were never computed. GPU emitters need fixed bounds set on the emitter or system.
- **Looping effect never stops or components pile up:** spawned with auto-destroy off and never
  deactivated, or the system loops when it should be one-shot.
- **Pooled component changes under you:** with `AutoRelease` the pool reuses it after it
  finishes. Use `ManualRelease` (and release it yourself) if you must keep driving it.
- **Gameplay can't read the particles:** GPU sim data isn't read back to the CPU. Use a CPU
  emitter for anything gameplay reacts to.
- **Following a Cascade tutorial:** different system. Port old assets with the Cascade To
  Niagara Converter plugin as a starting point.
- **Spawning from the Construction Script:** the spawn functions are marked unsafe during actor
  construction. Spawn from BeginPlay or later.
- **Wrong argument lands in the wrong slot:** `SpawnSystemAttached` has two overloads. The
  one without `Scale` (Blueprint-callable) takes `bAutoDestroy, bAutoActivate, PoolingMethod`
  like `SpawnSystemAtLocation`; the C++-only overload with `FVector Scale` takes
  `bAutoDestroy, PoolingMethod, bAutoActivate`. Check which one you are calling in
  `NiagaraFunctionLibrary.h` before passing optional arguments.

## References

- Epic docs: [Overview of Niagara Effects](https://dev.epicgames.com/documentation/unreal-engine/overview-of-niagara-effects-for-unreal-engine),
  [Niagara Debugger](https://dev.epicgames.com/documentation/unreal-engine/niagara-debugger-for-unreal-engine),
  [Console commands reference](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-console-commands-reference).

## Related skills

- `game-visuals` can help choose where a sparkle belongs and how it should react to light.
- `shader-programming`: particle material and shader concepts.
- `game-feel`: shake, hit-stop and timing around the effect.
- `unreal-cpp-gameplay`: module setup and the actors that spawn effects.
- `unreal-blueprints`: triggering effects from graphs.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- UE 5.9 fixes `NiagaraDataInterfaceWater` closest-body lookup with World Partition.
  If a water effect follows the wrong body on an older pin, reproduce by loading the
  emitter before and after the water cell. Check the engine change before rewriting it.
- UE 5.8 introduced Spawn By Trigger, Random Jitter and Ramp In/Out dynamic inputs
  and the `FiltersEnabled=` option on the debug HUD command.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [Niagara Debugger](https://dev.epicgames.com/documentation/unreal-engine/niagara-debugger-for-unreal-engine).


## Skill: `unreal-packaging`
*Source: awesome-gamedev-agent-skills-main*

# Unreal Packaging & Cooking

Turn a UE5 project into a build that starts on the right map and runs on a machine without the
editor, and make that build reproducible from a command line. Targets **UE 5.9**.

## When to use

- Producing a test or release build; choosing Development, Test or Shipping; setting the
  launch map and which content gets cooked.
- Scripting builds for CI with `RunUAT BuildCookRun`, or reading why one failed.
- Understanding where cooked and staged output goes, including the Zen store.

**When *not* to use:** store submission and depots → `steam-publish` / `itch-publish`.
Gameplay C++ compile errors → `unreal-cpp-gameplay`. Building the engine from source is out of
scope.

## Workflow

1. **Read the project and engine.** `EngineAssociation` in the `.uproject` is a version such
   as `5.9` for a Launcher engine and a GUID (or empty) for a source build; console platforms
   need a source build. Check that the platform SDK on the build machine meets the engine's
   minimum (see Version notes).
2. **Set what loads and what cooks.** Project Settings → Maps & Modes → **Game Default Map**
   (stored as `GameDefaultMap` in `Config/DefaultEngine.ini`). Maps that are only opened by
   name at runtime must be listed in Packaging → "List of maps to include in a packaged build"
   or cooked with `-map=`; assets loaded only by path need "Additional Asset Directories to
   Cook".
3. **Validate content:** `UnrealEditor-Cmd <Project>.uproject -run=DataValidation -unattended`
   and fix every error before cooking.
4. **Build with UAT** (default), even when the user packages from the editor, because the
   command line is reproducible:

   ```bash
   # From Engine/Build/BatchFiles (RunUAT.bat on Windows, RunUAT.sh on macOS and Linux)
   RunUAT BuildCookRun -project="<abs path>/MyGame.uproject" -noP4 \
     -platform=Win64 -clientconfig=Development \
     -build -cook -stage -pak -archive -archivedirectory="<abs path>/Builds" \
     -utf8output
   ```

   Swap `-clientconfig=Shipping` for release. Cook a subset with `-map=Start+Level01`.
   The editor path (Platforms → Windows → Package Project) and Project Launcher profiles run
   the same steps; a Launcher profile prints its full UAT command line in the Output Log.
5. **Read the logs on failure.** UAT prints the path of its log (`Log.txt`) and of the cook log
   (`Cook-*.txt`). Search them for `Error:`; the first error is usually the cause and the rest
   follow from it. Launcher engines on Windows write them under
   `%APPDATA%\Unreal Engine\AutomationTool\Logs\<engine path>`, source builds under
   `Engine/Programs/AutomationTool/Saved/Logs`.
6. **Run the packaged build (see Verify).** A finished cook proves the content converted, not
   that the game starts.

## Verify

Say which of these you ran and quote the lines that prove it.

1. **UAT result:** the run ends with `BUILD SUCCESSFUL` and exit code 0, and the archive
   directory contains the executable plus `.pak`/`.utoc`/`.ucas` files under
   `<Project>/Content/Paks`.
2. **Smoke-run a Development build** from the archive with a log file:
   `<archive>/Windows/MyGame.exe -log -unattended -windowed -ResX=1280 -ResY=720 -abslog="<dir>/smoke.log"`
   (on a machine without a GPU, add `-nullrhi`). Let it reach the first map, close it, then
   check the log for the expected `LoadMap(/Game/...)` line and for any `Fatal error`, `Error:`
   or missing-asset warnings.
3. **Launch the actual Shipping build** on a supported target when available.
   Shipping normally strips logging. Check the same content under Development or Test
   first. In Shipping, reach the main menu, start a session and quit through the game's
   menu. Report missing platform coverage explicitly.
4. **Optional:** if the project has automation tests, run them on the packaged Development
   build or in the editor as in `unreal-cpp-gameplay` before shipping.

## Gotchas

- **Black screen or empty level in the build:** Game Default Map is unset, or that map (or a
  map it opens by name) wasn't cooked.
- **Asset exists in the editor, missing in the build:** nothing hard-references it, so the
  cooker skipped it. Add its directory to cook, or reference it from a cooked asset.
- **`Saved/Cooked/<Platform>` has no `.uasset` files:** in 5.8 Zen Server is the cooked
  output store by default, so that folder holds only a small `ue.projectstore` marker. Ship
  the staged or archived folder, built with `-pak`. Staging to loose files without `-pak`
  produces a build that streams content from your Zen server and is not distributable.
- **Zen server starts and stops on every CI step:** for team and CI machines Epic recommends
  `LimitProcessLifetime=false` under `[Zen.AutoLaunch]` in `DefaultEngine.ini`; make sure the
  build agent tolerates the long-running `zenserver` process.
- **Shipping-only bug with no log:** Shipping strips `UE_LOG` and the console. Reproduce in a
  Test build, which keeps some tooling with Shipping-like optimizations.
- **No way to quit a Shipping build:** the console `quit` command isn't there. The game needs
  its own exit option.
- **Platform SDK errors early in the build:** the installed Visual Studio, Windows SDK or Xcode
  is older than the engine minimum, or a console platform is used with a Launcher engine.
- **First cook takes very long:** shaders and every asset cook from scratch; later cooks are
  incremental. A slow first cook is not a hang; watch the cook log grow.
- **Expecting Blueprint Nativization:** it was removed in UE5. Profile and move hot logic to
  C++ instead.

## References

- Epic docs: [Packaging Your Project](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project),
  [Build operations: cooking, packaging, deploying](https://dev.epicgames.com/documentation/unreal-engine/build-operations-cooking-packaging-deploying-and-running-projects-in-unreal-engine),
  [Zenserver as Cooked Output Store](https://dev.epicgames.com/documentation/unreal-engine/using-zen-storage-server-as-cooked-output-store-for-unreal-engine),
  [Unreal Automation Tool overview](https://dev.epicgames.com/documentation/unreal-engine/unreal-automation-tool-overview-for-unreal-engine).

## Related skills

- `steam-publish` / `itch-publish`: uploading the archived build.
- `unreal-cpp-gameplay`: compile errors and automation tests.
- `performance-optimization`: profiling the packaged build.

## Version notes

Reviewed the 5.9 release notes on 2026-12-14. The examples are based on 5.8
documentation. Check the specified engine version in the editor before shipping.

- On Windows use Visual Studio 2022 17.14+ (2026 recommended), MSVC 14.38+
  (14.50 recommended), Windows SDK 10.0.22621.0+ (10.0.26100.0 default).
  VS 2026 uses .NET 10. Linux uses Clang 20.1.8. On macOS use Xcode 16+,
  or 26.1.1 for Mac App Store builds. Check platform-specific requirements before
  updating an existing build machine.
- Web export is experimental. Even content-only projects require an engine built with
  Wasm support and Emscripten SDK 6.0.10. Set `WASM_EMSDK_ROOT` to the emsdk folder.
  The packaged launcher needs Python 3. Test a packaged level in a WebGPU browser
  (Epic lists Chromium 133 and iOS 27 as minimums). Default memory lowering caps
  the heap at 4 GB. Plan alternatives to Nanite, virtual shadow maps and hardware
  ray tracing. Verify load time, shader output, audio after interaction and replay.
- Zen Server became the default cooked output store in 5.8. Older projects can opt out.
- [UE 5.9 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-9-release-notes?application_version=5.9),
  [UE 5.8 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?application_version=5.8),
  [5.8.4 hotfix announcement](https://forums.unrealengine.com/t/5-8-4-hotfix-released/2842775).
