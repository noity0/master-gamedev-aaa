# Other Engines: Ebitengine, Defold, LÖVE, pygame & Roblox

Total bundled skills: **12**


## Index

- **`defold-core`** (awesome-gamedev-agent-skills-main): Builds and debugs Defold 1.14 games in Lua: collections, game objects, input focus, msg.post messaging, factories, collection proxies and Bob builds. Use for .collection or .script...
- **`ebitengine-game`** (awesome-gamedev-agent-skills-main): Creates, debugs and packages 2D games in Go with Ebitengine v2: a play-and-retry loop, input, pixel-art scaling, text, audio and desktop, WASM or mobile builds. Use when go.mod req...
- **`love2d-core`** (awesome-gamedev-agent-skills-main): Builds and debugs LÖVE (Love2D) 11.x games in Lua: main.lua callbacks, conf.lua, fixed steps, crisp pixel-art scaling, love.filesystem saves and a scripted run. Use when main.lua c...
- **`pygame-core`** (awesome-gamedev-agent-skills-main): Builds and debugs 2D games in Python with pygame-ce (imported as pygame): the event-update-draw loop, delta time, Surfaces and Rects, Sprite groups and headless tests. Use when cod...
- **`roblox-characters`** (awesome-gamedev-agent-skills-main): Roblox player characters: CharacterAdded lifecycle, Humanoid and HumanoidRootPart, R6, R15 and custom rigs, respawn and Tools. Use when a character script breaks after respawn, ani...
- **`roblox-datastores`** (awesome-gamedev-agent-skills-main): Roblox DataStoreService persistence: load on join, save on leave and BindToClose, UpdateAsync vs SetAsync, session locking and OrderedDataStore leaderboards. Use for lost player da...
- **`roblox-luau`** (awesome-gamedev-agent-skills-main): Writes and debugs Roblox Luau scripts, services and modules. Use for LocalScript execution, task scheduling, nil after joining, typed Luau, selene or luau-lsp errors. Not for remot...
- **`roblox-networking`** (awesome-gamedev-agent-skills-main): Roblox client-server networking and anti-exploit: RemoteEvent and RemoteFunction contracts, server authority, rate limits, hit validation and replication. Use when a remote trusts ...
- **`roblox-physics`** (awesome-gamedev-agent-skills-main): Handles Roblox physics, assemblies, constraints, collision groups, raycasts, shapecasts and network ownership. Use for jitter, tunnelling, unreliable Touched events, migrating Body...
- **`roblox-simulator-economy`** (awesome-gamedev-agent-skills-main): Roblox simulator, tycoon and idle-game economies in Luau: upgrade cost curves, income per second, rebirth pacing, big-number formatting and paid-egg odds, with a Lune calculator. U...
- **`roblox-studio-workflow`** (awesome-gamedev-agent-skills-main): Edits and tests a Roblox place or Rojo project. Use for where scripts and assets belong in Studio, CollectionService tags vs Attributes, source of truth, Studio MCP, execute_luau o...
- **`roblox-ui`** (awesome-gamedev-agent-skills-main): Roblox UI with ScreenGui and PlayerGui: ResetOnSpawn, UDim2 scale and offset, UIListLayout flex, safe areas, StyleSheet, gamepad selection and touch controls. Use for Roblox HUDs, ...


## Skill: `defold-core`
*Source: awesome-gamedev-agent-skills-main*

# Defold Core

Structure, wire and verify a Defold game: editor resource files, the Lua script lifecycle,
addressing and messages, runtime spawning and world loading, and a Bob build-and-run check.
Examples target **Defold 1.14.2**, built with Bob and tested on the headless engine. An existing project keeps its Defold version (see [Version](#version)).

## When to use

- Use when adding or fixing game objects, collections, scripts, input, messages, spawning or
  level loading in a Defold project (`game.project` in the root, `.collection`, `.go`,
  `.script`, `.gui_script` files), or when Bob reports a missing resource.

**When *not* to use:** plain Lua or LÖVE projects (`love2d-core`); GUI layout, sprites,
tilemaps and physics depth beyond the pointers in the references; engine-agnostic design
handled by the related skills below.

## Workflow

1. **Inspect first.** Read `game.project` (`[bootstrap] main_collection`, `[input]
   game_binding`, `[project] dependencies`), the main collection, and the scripts near the
   request. Follow the project's folder layout, id naming and message names; do not
   reorganize. Note which Defold/Bob version CI or the team uses.
2. **Edit the right file type.** Game objects (`.go`) hold components; collections
   (`.collection`) place game objects and other collections; logic goes in `.script`
   (game objects), `.gui_script` (GUI) or shared `.lua` modules. Editor files are
   protobuf text: keep their structure, and copy shapes from
   `references/file-formats.md` instead of guessing fields.
3. **Check references.** Run `python scripts/check_defold_project.py <project-dir>` (path
   relative to this skill folder; Python 3.10+, no Defold install needed). Fix every `ERROR`
   (missing or wrong-case `/paths`, a `game.project` path without the compiled `c` suffix,
   a `require` whose file does not exist). Warnings cover files nothing uses yet, unfetched
   library dependencies and runtime-loaded files. Re-run until it exits 0.
4. **Build with Bob.** `java -jar bob.jar --root . --variant headless --archive resolve
   build` needs JDK 25 and a `bob.jar` matching the project's Defold version. Exit 1 plus
   an `ERROR:` line means a broken reference or a Lua syntax error (with file and line);
   `references/file-formats.md` shows how to trace an error that names a generated file.
5. **Run it.** A build does not prove the game works. Run a headless bundle under a timeout
   (`references/build-and-run.md`) and read the log: `ERROR:SCRIPT:` lines are Lua runtime
   errors, `ERROR:GAMEOBJECT:` lines bad addresses or socket clashes. Require a line your
   test prints when it finishes; the exit code alone proves nothing. The headless engine has
   keyboard, mouse and screen disabled. Exercise the input handler with test data and use
   an editor or desktop bundle for physical input, rendering and layout when available.
   Say which checks remain.

## Patterns

### Project and resource references

`game.project` is an INI file in the project root. Resource paths everywhere are
root-absolute (`/main/player.go`). In `game.project` they name the **compiled** file, so the
source path gets a trailing `c`:

```ini
[bootstrap]
main_collection = /main/main.collectionc

[input]
game_binding = /input/game.input_bindingc
```

Bob builds only what is reachable from `game.project`; `/builtins/...` ships with the engine.

### Collections, game objects, components

A collection places instances and can override script properties per instance; a game object
lists file components and embedded components (escaped `data:` strings). Full verified
files are in `references/file-formats.md`.

```text
# main.collection (excerpt): place player.go and override its script's speed
instances {
  id: "player"
  prototype: "/main/player.go"
  component_properties {
    id: "player"
    properties { id: "speed" value: "250.0" type: PROPERTY_TYPE_NUMBER }
  }
}
```

### Script lifecycle, `self` and properties

```lua
go.property("speed", 200)                   -- top level only, literal default; editable per instance

local LEFT = hash("left")                   -- hash ids once, not every frame
local RIGHT = hash("right")
local FIRE = hash("fire")

function init(self)
	msg.post(".", "acquire_input_focus")    -- no focus, no on_input calls
	self.held = {}                          -- per-instance state lives on self
end

function update(self, dt)
	local dir = (self.held[RIGHT] and 1 or 0) - (self.held[LEFT] and 1 or 0)
	if dir ~= 0 then
		local pos = go.get_position()
		pos.x = pos.x + dir * self.speed * dt    -- dt-scaled: same speed at any frame rate
		go.set_position(pos)
	end
end

function on_input(self, action_id, action)
	if action_id == LEFT or action_id == RIGHT then
		if action.pressed then self.held[action_id] = true
		elseif action.released then self.held[action_id] = nil end
		return true                         -- consumed: listeners lower on the stack skip it
	elseif action_id == FIRE and action.pressed then
		factory.create("#bulletfactory", go.get_position(), nil,
			{ velocity = vmath.vector3(0, 600, 0) })
		return true
	end
end

function final(self)
	msg.post(".", "release_input_focus")
end
```

Callbacks: `init`, `final`, `fixed_update`, `update`, `late_update` (after every `update`,
before render), `on_message`, `on_input`, `on_reload`. Update order between game
objects is unspecified. `fixed_update` runs 0..N times per frame at `[engine]
fixed_update_frequency`; set `[physics] use_fixed_timestep = 1` too so physics steps at the
same rate, and put physics-driven code there. `self` is userdata: store
fields on it, but `pairs(self)` and `pprint(self)` do not work. Property types: number,
boolean, hash, `msg.url`, `vmath.vector3`/`vector4`, `vmath.quat`, resources such as
`resource.atlas("/main/main.atlas")`, and (since 1.13.2) strings.

### Input bindings and the input stack

`.input_binding` maps devices to action names (`key_trigger`, `mouse_trigger`, plus
gamepad, touch and text triggers). Every component that acquired focus sits on an input
stack; the last to acquire is on top and gets input first, and returning `true` from
`on_input` stops it there, which is how pause menus block gameplay input. Key actions report
`pressed` and `released`; track held keys yourself as above. Since 1.14.1, `action.source`
is a hash (`mouse`, `touch`, `keyboard`, `gamepad`, `text` or `accelerometer`), which tells a
real mouse click from one simulated by touch.

### Addressing and messages

A URL is `[socket:][path][#fragment]`: `"."` is this game object, `"#"` this component,
`"#sprite"` a sibling component, `"enemy#ai"` a relative object, `"/manager#controller"` an
absolute one, `"main:/loader#loader"` an object in another world. Collections create naming
scopes, so a string id is resolved relative to the sender's collection; a pre-hashed id is
always absolute.

```lua
msg.post("/manager#controller", "enemy_spotted", { id = go.get_id() })

function on_message(self, message_id, message, sender)
	if message_id == hash("enemy_spotted") then
		print("from", sender, "id", message.id)
	end
end
```

Messages are queued and dispatched later in the frame; the table is capped at 2 KB. A bad
address logs `ERROR:GAMEOBJECT: Instance '/x' could not be found when dispatching message`.

### Factories and collection factories

```lua
-- factory component "#bulletfactory" -> one game object; properties override go.property values
local id = factory.create("#bulletfactory", pos, nil, { velocity = vmath.vector3(0, 600, 0) })

-- collectionfactory component "#wavefactory" -> table of collection ids -> new instance ids
local ids = collectionfactory.create("#wavefactory", vmath.vector3(480, 500, 0))
local leader = ids[hash("/leader")]         -- e.g. hash: [/collection0/leader]
go.delete(ids, true)                        -- later: delete them and their children
```

Position and rotation default to the spawning object's. `go.delete()` takes effect at the
end of the frame. Per-instance properties for a collection factory are keyed by id:
`{ [hash("/leader")] = { hp = 5 } }`.

### Collection proxies (load another world)

```lua
-- excerpt from the loader script; the collection's "#levelproxy" component is a collectionproxy
function init(self)
	msg.post(".", "acquire_input_focus")        -- else the loaded world gets no input
	msg.post("#levelproxy", "async_load")       -- or "load"
end

function on_message(self, message_id, message, sender)
	if message_id == hash("proxy_loaded") then
		msg.post(sender, "init")
		msg.post(sender, "enable")
	elseif message_id == hash("level_done") then
		msg.post("#levelproxy", "unload")       -- disables and finalizes first
	elseif message_id == hash("proxy_unloaded") then
		-- safe to load the next level here
	end
end
```

The loaded world's socket is the **`name:` of the loaded collection file**, so scripts in it
reply with `msg.post("main:/loader#loader", ...)` and its own URLs read
`level1:/level#level`. `set_time_step { factor = 0, mode = 0 }` pauses a proxy world.

## Version

`game.project` has no engine version key. Use the Defold editor or `bob.jar` version the
project is built with (CI often pins a release sha1), and `library.defold_min_version` when the
project is a library. `java -jar bob.jar --version` prints the version and sha1. Keep that
version; do not migrate unless asked.

## Gotchas

- **Bob: `the bootstrap.main_collection '/main/main.collectio' can't be found`** → the
  setting lacks the compiled suffix and Bob stripped the last letter. Write
  `/main/main.collectionc` (same for `input.game_binding` → `.input_bindingc`).
- **Bob: `ERROR: build/default/_generated_….factory:0: the prototype '/main/x.go' can't be
  found`** → an embedded component in some `.go` points at a missing file. Search the
  sources for the quoted path (`/main/x.go`), not the generated name, or run the checker.
- **`on_input` never fires** → the object never sent `acquire_input_focus`, the action name
  differs from the binding, `input.game_binding` points elsewhere, or a listener higher on
  the stack returns `true`.
- **Input dead inside a proxy-loaded level** → the game object holding the collection proxy
  did not acquire input focus.
- **`already a socket with the same name` and the proxy never sends `proxy_loaded`** → the
  loaded collection's `name:` equals an already loaded world (often both are `"main"` or
  `"default"`). Give every proxied collection a unique name.
- **`fixed_update` never runs** → `[engine] fixed_update_frequency` is 0 (default 60). For
  physics also set `[physics] use_fixed_timestep = 1`, as the manual requires both.
- **`module 'modules.util' not found` at run time although Bob succeeded** → the same file
  is required under two spellings (`require "modules/util"` in one place,
  `require "modules.util"` in another). The engine registers a module file under the first
  name it is loaded with, so the other spelling fails when its script loads. Use the dotted
  path from the project root everywhere, `require "modules.util"` for `/modules/util.lua`.
- **An HTML5 build shows a black screen or shader errors only on old WebGL 1 devices, after
  moving to 1.14.1** → 1.14.1 stopped compiling GLES 2.0 / WebGL 1 shaders by default. Set
  `[shader] exclude_gles_sm100 = 0` in `game.project` if the game must still run there.
- **Bob fails at once with `UnsupportedClassVersionError … class file version 69.0`** →
  Bob 1.14.x needs Java 25; an older JDK is on the `PATH`.
- **`tostring(id)` prints `hash: [<unknown:…>]`** → hashes keep their source text only in
  debug builds. Compare hashes, never their strings.
- **A second engine logs `Failed to initialize Remotery`, or a test run never ends** → the
  debug engine opens an engine service (port 8001 when started from the command line), a log
  server and a profiler port, and waits forever without `sys.exit`. Run one engine at a time
  and always use a timeout.

## References

- Read `references/file-formats.md` before writing or repairing editor files by hand, or
  when a Bob error names a generated file: verified minimal `game.project`, `.collection`,
  `.go`, `.atlas`, `.input_binding` and script files, and how to trace errors to a source.
- Read `references/build-and-run.md` when you build, bundle or smoke-test: Java and
  `bob.jar` downloads, Bob commands, platforms and variants, the headless smoke test with
  timeout and log checks, ports, and manual pointers for GUI, sprites, tilemaps and
  collision objects.
- Run `scripts/check_defold_project.py` after editing resource files (workflow step 3);
  `--help` lists every check.

## Related skills

- `input-systems` — rebinding, gamepad support and buffering on top of Defold bindings.
- `game-ui-ux` — HUD and menu design to build with GUI scenes and `.gui_script`.
- `physics-tuning` — fixed-timestep and collision tuning for collision objects.
- `camera-systems` — follow/deadzone logic, typically applied in `late_update`.
- `save-systems` — save formats and slots; pair with Defold's `sys.save`/`sys.load`.
- `game-feel` — juice built from `go.animate` and timers.
- `platformer`, `level-design` — genre and layout guidance that binds to this skill.
- `love2d-core` — the other Lua engine in this catalog, for LÖVE projects.

## Version notes

Last verified: 2026-12-14.

- [Defold 1.14.2](https://defold.com/2026/12/10/Defold-1-14-2/) defaults to DirectX 12
  on Windows and Vulkan on Linux, with OpenGL fallback. For a rendering regression, record
  the graphics adapter actually selected at startup. Headless runs cannot exercise it.
- Rebuilt the example with Bob 1.14.2 (engine `6e41e89fcfe6b560631b4387edbe3740c398f73c`)
  and Java 25 on Windows and Ubuntu x86_64. Verified the player property override, simulated fire,
  collection factory and proxy lifecycle in a headless bundle.

- Defold 1.14.1 became the stable release on 2026-11-10 (sha1
  `ee283d4dad9fa451dd6399d83602e1dc25133681`); 1.14.0 was released on 2026-10-12.
- 1.14.1 changes that touch this skill: GLES 2.0 / WebGL 1 shaders are excluded by default
  (`[shader] exclude_gles_sm100` now defaults to 1), `action.source` in `on_input`, and the
  debug and headless engines print an OpenAPI URL for their engine service at startup.
- Bob 1.14.1 needs OpenJDK 25 (its classes are version 69).
- The example project in the references (player, factory, collection factory, proxy-loaded
  level), the smoke bundle and the quoted build and runtime errors were rebuilt with Bob
  1.14.1 and run on the 1.14.1 `dmengine_headless` with Temurin 25.0.5 on Linux x86_64.
  `action.source` was not run (the headless engine has no input); it comes from the
  release notes.
- Sources: [stable info.json](https://d.defold.com/stable/info.json),
  [1.14.1 release](https://github.com/defold/defold/releases/tag/1.14.1),
  [1.14.1 release notes (beta post)](https://forum.defold.com/t/defold-1-14-1-beta/83389),
  [GLES 2.0 default change (PR #13543)](https://github.com/defold/defold/pull/13543),
  [Bob manual](https://defold.com/manuals/bob/).


## Skill: `ebitengine-game`
*Source: awesome-gamedev-agent-skills-main*

# Ebitengine game

Deliver a game that is understandable, responsive and complete at the requested scope. A
scaffold, a clean build or a good screenshot alone is not a finished game. For a focused
fix, keep the project's design and touch only the affected behaviour.

The bundled starter targets **Ebitengine v2.10.7 / Go 1.25+**. Keep an existing project's
versions unless an upgrade is needed and authorized, and check the pinned version's API
before using newer or experimental APIs. Only the bundled scripts and starter are tested
deliverables; reference snippets are patterns to adapt.

## Delivery workflow

1. **Inspect and decide.** Read repository instructions, `go.mod`, the `RunGame` entry
   point and existing tests and assets. For a new game, read
   [Design and quality](references/design-and-quality.md). Settle the player's goal,
   repeated decision, consequence, end/retry path, look, platform and inputs; infer
   defaults and ask only about choices that change the product. Write a short brief with
   observable acceptance criteria into the project.
2. **Build a representative playable slice.** Make the central interaction and its
   feedback work with the intended controls and look before adding content. Calibrate
   content against what the player can actually do. For an art set, fix perspective,
   scale, anchors and palette first ([Assets and animation](references/assets-and-animation.md)).
3. **Complete and refine.** Implement the promised start → play → outcome →
   retry/continue loop (or the right persistent/sandbox loop). Refine hierarchy,
   animation, sound, difficulty and transitions in context, reading only the references
   for the systems you use. Fix the defects you find within this delivery.
4. **Verify the product** with the commands under Verification: rules and transitions in
   tests, real input paths, rendered states at important moments, and every promised
   target built. Include failure/retry and boundary cases. For multi-step scripted
   interactions, pair each image with the game state at the same tick
   ([Playtest diagnostics](references/playtest-diagnostics.md)).
5. **Hand off.** Give launch/build instructions, actual artifact paths and asset licences.
   Pair scripted routes with real input when possible. Record frame timing or audio on
   a supported device for changes to feel or mix. Identify hardware checks a headless run
   cannot cover. Seek permission for publishing, purchases and uploads.

## Starting a project

Run the scripts from this skill's directory (set `skill_dir` to where it is installed):

```sh
python3 "$skill_dir/scripts/new_game.py" --out mygame \
  --module example.com/mygame --title "My Game"
cd mygame
go mod tidy
go test ./world/...
```

The starter is a small **platformer** that demonstrates scenes, action input, text, sound,
a camera, pause and scripted capture. It is an integration example, not a template for
every genre: a puzzle or card game should drop gravity, jumping, camera scrolling and the
platformer HUD. Existing projects rarely need it. `--ci` adds a GitHub Actions workflow
and its tools; read its triggers, targets and release steps before enabling it. For a
macOS release, `scripts/package_macos_app.py` assembles a (universal) `.app` from built
binaries; run it with `--help` first, and sign and notarize separately on a Mac.

## Loop and resource contracts

| Method | Responsibility | Important distinction |
| --- | --- | --- |
| `Update() error` | Sample actions, advance simulation, apply scene changes, trigger event audio | 60 fixed ticks/s by default. Catch-up updates, focus pauses and slow machines change the real schedule. |
| `Draw(screen *ebiten.Image)` | Render the state the updates produced | Not one call per tick. Never advance gameplay, consume input edges or start sounds here. |
| `Layout(outsideW, outsideH int) (int, int)` | Choose the logical size for rendering and input | Fixed and responsive designs are both valid; check small windows, aspect ratio and readability. |

- Express durations in ticks or an explicit fixed `dt` (30 ticks = 0.5 s at 60 TPS).
- Return `ebiten.Termination` from `Update` for a clean stop; propagate other errors out of
  `RunGame`.
- Decode images and parse font sources once; reuse offscreens and hot-path slices.
- Keep rules apart from device and GPU code so they are testable. A small game does not
  need an ECS, scene stack or service layer.

## Essential Ebitengine choices

- **Input:** map devices to actions in `Update`; separate held, pressed and released;
  check gamepad availability and apply stick dead zones. [Input](references/input.md).
- **Rendering:** `GeoM` operations apply in call order. Choose sampling deliberately for
  pixel art versus smooth art. A custom final-screen transform needs matching pointer
  conversion. [Rendering](references/rendering.md).
- **Text/UI:** keep a suitable existing bitmap or atlas renderer; new outline-font code uses
  `text/v2` with fonts that cover the shipped scripts (and their licences). Measure real
  strings and check focus and long text. [Text/UI](references/text-and-ui.md).
- **Audio:** one `audio.Context` per process; match sample rate and PCM format; give
  overlapping effects their own players. [Audio](references/audio.md).
- **Systems:** tweens, particles, shake, physics and map loaders are optional helpers for
  the central interaction. [Gameplay systems](references/gameplay-systems.md).
- **State:** queue external callbacks into `Update`, make reset/retry complete, split
  gameplay and cosmetic randomness, and test saves when persistence is promised.
  [Architecture/testing](references/architecture-and-testing.md).

## Verification

Run from the game directory and keep `go.mod` and `go.sum`. `-buildvcs=false` avoids
depending on surrounding Git metadata.

```sh
go vet ./...
go test ./world/...   # the starter's GPU-independent rules; run your other packages too
python3 "$skill_dir/scripts/check_ebitengine.py" .
go build -buildvcs=false -o game .
```

Run the checker after changing loop, input or audio code or when reviewing old APIs. It is
a read-only text scan: warnings (deprecated APIs, `ReadPixels`, work in `Draw`) need a look
in context, and notes (ambiguous `.At()` calls the scanner cannot type) never fail
`--strict`. `--json` prints the shared checker schema with `note_count` and `notes`;
`--max-issues N` caps the report without changing totals. A clean result proves neither
correctness nor quality.

Capture the starter with `-demo -shot frame.png -shot-tick 240`. On Linux, use a virtual
display and, if there is no sound card, a null ALSA device without touching `HOME`:

```sh
audio_config=$(mktemp)
printf 'pcm.!default { type null }\n' > "$audio_config"
ALSA_CONFIG_PATH="$audio_config" xvfb-run -a ./game \
  -demo -shot frame.png -shot-tick 240
rm "$audio_config"
```

Open the PNG, then capture other states that matter: first play, a busy moment, failure and
the outcome screen. Once the game differs from the template, update the scripted actions and
capture points; the template demo proves nothing about another loop. Tests that initialize
graphics need `xvfb-run -a` on Linux. For injected input and replay tests, v2.10's opt-in
`exp/vmhost` is covered in [Architecture/testing](references/architecture-and-testing.md).

Build only the promised targets, for example:

```sh
GOOS=windows GOARCH=amd64 go build -buildvcs=false -o game.exe .
GOOS=js GOARCH=wasm go build -buildvcs=false -o game.wasm .
```

Cross-compiling proves buildability, not runtime support. Serve browser builds over HTTP
and check the console, input and audio. Native SDKs, store bindings and cgo dependencies add
requirements beyond Ebitengine's pure-Go desktop backend.

## Gotchas

- **A key press is sometimes missed, or fires twice** → input edges (`inpututil.IsKeyJustPressed`
  and friends) are tick-based. Read them once per tick in `Update`, never in `Draw`, and
  combine bindings before computing an action's edge.
- **Animation or gameplay speed changes with the monitor's refresh rate** → state advances
  in `Draw`, or code uses `ActualTPS`/`ActualFPS` as a delta. Advance in `Update` by ticks.
  `SetTPS` changes the whole clock, so it is not a slow-motion switch.
- **Sprite rotates around the wrong point or drifts** → `GeoM` applies in call order:
  translate the pivot to the origin, scale and rotate, then translate to the position.
- **Pixel art is blurry or uneven** → sampling and scale policy were not chosen. Read the
  scaling section of the rendering reference; strict integer scaling with a custom final
  screen also needs matching cursor conversion.
- **A sound plays about 9% fast and high, or as noise** → `DecodeF32` does not resample, and
  F32 streams need the `…F32` players. Convert assets to the context rate or use
  `DecodeWithSampleRate` with `NewPlayer`.
- **`audio: context is already created` panic** → `audio.NewContext` ran twice. Create one
  context at start-up and pass it around (`audio.CurrentContext()` returns it).
- **A rapid sound effect cuts itself off** → one `audio.Player` is rewound for every hit.
  Use a small voice pool and cap concurrent voices.
- **No sound in the browser** → browsers allow audio only after a user gesture. Start
  music from a title-screen action and check `ctx.IsReady()`; an embedding iframe needs
  `allow="autoplay"`.
- **Frame rate drops when text is on screen** → a font file is parsed with
  `text.NewGoTextFaceSource` every frame, or `Size` is animated (glyphs are rebuilt per
  size). Parse each font once and keep the source; to zoom text, scale a pre-drawn image.
- **The HUD shows an old value** → text was cached (an image or a wrapped layout) and not
  rebuilt when the value changed. Rebuild the cache on change, or draw the text directly.
- **The game hangs or slows at a `ReadPixels`/`At` call** → GPU readback waits for the GPU,
  and `ReadPixels` cannot run before `RunGame`. Keep it to tests and screenshots.
- **Deprecation warnings from the checker** → `ebiten.DeviceScaleFactor` →
  `ebiten.Monitor().DeviceScaleFactor()`; `inpututil.PressedKeys` →
  `AppendPressedKeys`; `ebiten.GamepadIDs`/`TouchIDs` → `AppendGamepadIDs`/`AppendTouchIDs`;
  `text.Advance` → `text.AdvanceAt`. Deprecated code still builds; change it when touched.
- **Visible stutter when the frame rate is near the TPS (or a multiple of it), at startup or
  after a long frame** → fixed in v2.10.6 (issue 4015). Upgrade an older v2.10 pin before
  tuning the game's own timing.
- **`go: go.mod requires go >= 1.25.0 (running go 1.22…; GOTOOLCHAIN=local)`** → the local
  Go is older than v2.10 needs. Install
  Go 1.25+, or allow the toolchain download (`GOTOOLCHAIN=auto`, the default).

## Compose within this catalog

This skill owns Ebitengine and Go APIs. For portable design, pair it with the relevant
discipline (`game-ui-ux`, `game-feel`, `audio-design`, `create-game-assets`,
`input-systems`, `performance-optimization`, `save-systems`), a genre skill or a shipping
workflow, and bind their engine slots to this skill's references rather than another
engine's code. The folder also works on its own.

## Read as needed

- [Design and quality](references/design-and-quality.md): for a new game or redesign; brief,
  genre structure, complete loop, presentation and playtest acceptance.
- [Project and builds](references/project-and-builds.md): when setting up, building desktop,
  WASM or mobile targets, or writing the release checklist.
- [Rendering](references/rendering.md), [input](references/input.md),
  [text/UI](references/text-and-ui.md), [audio](references/audio.md): when changing that
  system.
- [Assets and animation](references/assets-and-animation.md): when making or importing an
  art set; shared visual rules, pivots and sprite-sheet checks.
- [Playtest diagnostics](references/playtest-diagnostics.md): when scripting interactions or
  reproducing a failure; controlled ticks with paired state and image evidence.
- [Architecture/testing](references/architecture-and-testing.md): when structuring scenes,
  entities, saves, randomness or tests, or using `exp/vmhost`.
- [Gameplay systems](references/gameplay-systems.md): when adding tweens, animation state,
  particles, shake and hit-stop, or rigid bodies. [Tiled maps](references/tilemaps.md):
  only when levels come from Tiled.
- [Networking](references/networking.md): only for requested online play.
- [Publishing/platforms](references/publishing-and-platforms.md),
  [monetization](references/monetization.md), [CI/release](references/ci-and-release.md):
  only for requested distribution, store or automation work.

Ebitengine's own repository has agent skills under `skills/` on its main branch
(`run-ebitengine-app-headless`, `writing-kage-shaders`, `avoiding-blurry-ebitengine-rendering`,
`efficient-ebitengine-rendering`). Use them when installed for headless input injection,
Kage shaders and rendering performance, and check that what they describe exists in the
project's pinned version: they track the next release.

## Version notes

Last verified 2026-12-14. The starter targets v2.10.7 with Go 1.25+.
Ran `go mod tidy`, `go test ./...`, `go vet ./...` and Windows and JS/WASM builds
using Go 1.27.5. The v2.10.6 starter was also tested with Go 1.25.0 and Xvfb.

- v2.10.7 fixes image operations such as `WritePixels` waiting for a refresh when called
  from another goroutine and a lost first keystroke during macOS IME composition.
- v2.10.6 fixed the internal tick clock stutter after long frames (issue 4015).

- Sources: [Go module proxy](https://proxy.golang.org/github.com/hajimehoshi/ebiten/v2/@latest),
  [v2.10.7 release](https://github.com/hajimehoshi/ebiten/releases/tag/v2.10.7),
  [v2.10 release notes](https://ebitengine.org/en/documents/2.10.html),
  [v2.10.5...v2.10.6 diff](https://github.com/hajimehoshi/ebiten/compare/v2.10.5...v2.10.6),
  [issue 4015](https://github.com/hajimehoshi/ebiten/issues/4015),
  [repository skills](https://github.com/hajimehoshi/ebiten/tree/main/skills).


## Skill: `love2d-core`
*Source: awesome-gamedev-agent-skills-main*

# LÖVE (Love2D) Core

Build and debug a LÖVE game. New code targets **LÖVE 11.5**, the current stable release;
12.0 is unreleased and changes APIs, so do not copy 12.0 examples into an 11.x game.

## When to use

- Starting a LÖVE game, or fixing its loop, timing, input, drawing, scaling, saving or
  screen flow.
- Any folder with `main.lua` calling `love.*`, a `conf.lua`, or a `.love` archive.

**When not to use:** Defold (also Lua, but `game.project` and `.script` files); physics
joints, shaders and networking beyond pointers; portable design owned by related skills.

## Workflow

1. **Read `conf.lua` first.** `t.version` names the target LÖVE version and `t.identity`
   the save folder. Keep the project's version; ask before porting between 0.10, 11 and 12.
2. **Load once, draw often.** Create images, fonts, canvases and sounds in `love.load` (or
   a loader), never inside `love.draw` or `love.update`.
3. **Simulate in steps.** Scale motion by `dt`; for physics, collisions or replays use the
   fixed-step accumulator below.
4. **Wrap world drawing in `push`/`pop`** and draw the HUD after `pop`, in screen space.
5. **Verify.** Run the example under a timeout. Read its output and open the screenshot
   in the save directory. Check actual controls and audio where supported. Be specific
   about what you ran and any untested hardware.

## A runnable example

In a new folder, save the first block as `conf.lua` and the second as `main.lua`. Use the
left and right keys. The example draws its own sprite and uses a separate save identity.

### conf.lua with an error-exit hook

```lua
function love.conf(t)
    t.version = "11.5"               -- warns when run on another LÖVE version
    t.identity = "love-skill-demo"           -- save folder name; set it before the first release
    t.window.width, t.window.height = 960, 540
end

-- Under --frames, print errors and exit 1 instead of showing the blue error screen.
-- conf.lua runs before main.lua, so this also catches syntax errors in main.lua.
local argv = table.concat(arg or {}, " ")
if argv:find("--frames", 1, true) or argv:find("--shot", 1, true) then
    function love.errorhandler(msg)
        print("ERROR: " .. tostring(msg) .. debug.traceback("", 2))
        return function() return 1 end
    end
end
```

### main.lua with a fixed step and a scripted run

```lua
local STEP = 1 / 60
local acc = 0
local check = { frames = nil, shot = nil, count = 0 }
local W, H = 320, 180
local player, canvas
local cam = { x = 0, y = 0 }

function love.load(args)             -- args: command-line arguments after the game folder
    for i, a in ipairs(args) do
        if a == "--frames" then
            local n = tonumber(args[i + 1])
            assert(n and n > 0 and n % 1 == 0, "expected positive --frames count")
            check.frames = n
        elseif a == "--shot" then
            check.shot = assert(args[i + 1], "missing screenshot filename")
        end
    end
    assert(not check.shot or check.frames, "--shot needs --frames")
    love.graphics.setDefaultFilter("nearest", "nearest")
    canvas = love.graphics.newCanvas(W, H)
    player = { x = 100, y = 100, speed = 120 }            -- pixels per second
end

local function step(dt)
    local dx = (love.keyboard.isDown("right") and 1 or 0)
             - (love.keyboard.isDown("left") and 1 or 0)
    player.x = math.max(8, math.min(W - 8, player.x + dx * player.speed * dt))
end

function love.update(dt)
    if check.frames == check.count then
        print("RUN OK frames=" .. check.count .. " save=" .. love.filesystem.getSaveDirectory())
        check.frames = nil
        love.event.quit(0)
        return
    end
    if check.frames then dt = STEP end  -- repeatable scripted run
    acc = acc + math.min(dt, 0.25)   -- clamp stalls so the loop cannot spiral
    while acc >= STEP do
        step(STEP)
        acc = acc - STEP
    end
    check.count = check.count + 1
end

function love.draw()
    love.graphics.setCanvas(canvas)
    love.graphics.clear(0.1, 0.1, 0.12)
    love.graphics.push()
    love.graphics.translate(-math.floor(cam.x), -math.floor(cam.y))  -- whole pixels
    love.graphics.setColor(1, 0.7, 0.25)
    love.graphics.circle("fill", math.floor(player.x), math.floor(player.y), 8)
    love.graphics.pop()              -- every push needs a pop, even on an early return
    love.graphics.setColor(1, 1, 1)
    love.graphics.print("Move with left and right", 8, 8)  -- screen space
    love.graphics.setCanvas()

    local w, h = love.graphics.getDimensions()
    local s = math.max(1, math.floor(math.min(w / W, h / H)))  -- integer scale only
    love.graphics.draw(canvas, math.floor((w - W * s) / 2), math.floor((h - H * s) / 2), 0, s, s)
    if check.frames == check.count and check.shot then
        love.graphics.captureScreenshot(check.shot)
    end
end
```

Use `love.keypressed(key, scancode, isrepeat)` for one-off actions. Sample
`love.keyboard.isDown` inside `step` for held movement. Keep the direction keys
released for a stationary capture. For a replay, drive `step` from a fixed input trace.

For saves, write data with `love.filesystem.write("save.json", text)`. Read it with
`love.filesystem.read` and use your project's JSON decoder. Avoid executing saved data.

## The check to run

```sh
love --version
timeout 30 love . --frames 120 --shot frame.png; echo "exit=$?"
```

Expect `RUN OK` and exit 0; exit 1 prints the Lua error and traceback; exit 124 means the
game hung or the error hook is missing. The PNG is in the printed save directory, not the
project folder. On a Linux machine without a display, run `xvfb-run -a love . …`; if OpenAL
cannot open a sound device there, point `ALSA_CONFIG_PATH` at a file containing
`pcm.!default { type null }`.

## Gotchas

- **Pixel art looks blurry** → images default to linear filtering. Call
  `love.graphics.setDefaultFilter("nearest", "nearest")` before creating images, fonts or
  canvases (earlier objects keep `linear`), draw to a low-resolution canvas, scale it by a
  whole number, and round camera offsets.
- **`Maximum stack depth reached (more pushes than pops?)`** → a `push` without a matching
  `pop`, often skipped by an early `return` in `love.draw`. The stack survives across frames
  and holds 128 entries, so one unmatched `push` per frame fails about 128 frames (~2 s at
  60 fps) after the bad code first ran. `Minimum stack depth reached` is the reverse.
- **Save file missing from the project folder** → `love.filesystem.write` only writes to the
  save directory (`love.filesystem.getSaveDirectory()`, named by `t.identity`; on Linux
  `~/.local/share/love/<identity>`). The game folder is read-only. Changing `t.identity`
  after release orphans players' saves.
- **A module's state resets or is duplicated** → it was required with two spellings.
  `require("screens.menu")` and `require("screens/menu")` load two separate copies. Always
  use dotted paths from the game root.
- **Same "random" level every run** → LuaJIT's `math.random` is not seeded at startup, while
  `love.math.random` is. Use `love.math.random` (or `love.math.newRandomGenerator(seed)` for
  replayable runs).
- **Speed changes with frame rate, or objects tunnel after a stall** → scale by `dt`, clamp
  `dt`, and step physics and collisions at a fixed rate.
- **The game freezes on the blue error screen in a scripted run** → the default error
  handler waits for the user. Use the `conf.lua` hook above so errors print and exit 1.
- **Colours come out white or fully opaque** → 11.x colours are 0–1. `setColor(128, 234,
  255)` draws white; use `love.math.colorFromBytes(128, 234, 255)` for byte values.
- **Everything is tinted after one `setColor`** → colour is global state. Reset with
  `love.graphics.setColor(1, 1, 1)` before drawing images and text.
- **`love.conf` has no effect** → it must be in `conf.lua`, which runs before `main.lua`.
- **Holding a key fires `love.keypressed` once** → key repeat is off by default.
  `love.keyboard.setKeyRepeat(true)` enables it; repeats arrive with `isrepeat == true`.
- **Memory climbs and frames slow down** → `newFont`, `newImage` or `newCanvas` is called
  every frame. Create them once and reuse them.

## References

- Read `references/state-stack.md` when the game needs menus, pause overlays or several
  screens: a complete push/pop screen manager with delegated callbacks and example screens.

## Related skills

- `save-systems` — save formats, slots and migration; `input-systems` — rebinding and
  gamepads.
- `defold-core` — the other Lua engine in this catalog; `pygame-core` — the same loop in
  Python.

## Version notes

Example tested 2026-12-14 on Linux with the 11.5 AppImage, offscreen SDL driver and
null audio. The tests check screenshot output and nonzero exits for bad input or code.

- LÖVE 11.5 (2023-12-03) is the latest stable release; 12.0 has no stable release yet.
- The patterns, the check commands and the behaviour in Gotchas (filters, `require`
  spellings, seeding, push/pop errors across frames, save directory, error hook,
  `colorFromBytes`, key repeat) were run with the official LÖVE 11.5 x86_64 AppImage under
  Xvfb. Taken from the wiki only: `t.window.vsync` is a number since 11.0 and
  `love.math.colorFromBytes` arrived in 11.3.
- Sources: [LÖVE releases](https://github.com/love2d/love/releases),
  [love2d.org](https://love2d.org/), [11.5 `love.run`
  source](https://github.com/love2d/love/blob/11.5/src/modules/love/callbacks.lua),
  [love.filesystem](https://love2d.org/wiki/love.filesystem),
  [love.graphics.setDefaultFilter](https://love2d.org/wiki/love.graphics.setDefaultFilter),
  [Config Files](https://love2d.org/wiki/Config_Files).


## Skill: `pygame-core`
*Source: awesome-gamedev-agent-skills-main*

# pygame Core

Build and debug a pygame game. New code targets **pygame-ce 2.5.8**, the maintained
community fork; it installs as `pygame-ce` and imports as `pygame`. Legacy `pygame` 2.6
code mostly runs unchanged; pygame-ce-only APIs such as `FRect` and `get_frect()` need the
fork, which `getattr(pygame, "IS_CE", False)` detects.

## When to use

- Starting a pygame game, or fixing its loop, speed, input, drawing, sprite groups,
  collision, audio or text.
- Any project with `import pygame`, whichever package provides it.

**When not to use:** Python questions unrelated to pygame; 3D; portable design work owned by
the related skills below.

## Workflow

1. **Check the install.** `python -c "import pygame; print(pygame.version.ver,
   getattr(pygame, 'IS_CE', False))"`. Keep the project's package; for a new project use
   `pip install pygame-ce`.
2. **Keep logic testable.** Put rules in classes or functions that take `dt` and an input
   snapshot, so a test can drive them without a window. Only the loop touches the display.
3. **One loop per frame:** drain events, update with a clamped `dt`, draw, `flip()`. Use
   pixels per second, and float positions (`FRect` or `Vector2`).
4. **Load assets after `set_mode`**, then `convert()` / `convert_alpha()` once each.
5. **Verify.** Exercise movement with fixed inputs, run the dummy display and inspect the
   PNG. Then try actual keys and sound in a running build if available. Report which of
   these worked and where a device check is still missing.

## A loop that can run headless

Save the example as `main.py` in a fresh pygame-ce project. It draws its own sprite.
Use the arrow keys to move. For an image file, call `pygame.image.load(path).convert_alpha()`
after opening the display.

```python
import argparse
import pygame

def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--frames", type=int, default=0, help="quit after N frames (0 = run)")
    ap.add_argument("--shot", help="save the last frame to this PNG")
    args = ap.parse_args(argv)

    if args.frames < 0 or (args.shot and not args.frames):
        ap.error("use --shot with a positive --frames count")

    pygame.init()
    flags = 0 if pygame.display.get_driver() == "dummy" else pygame.SCALED
    screen = pygame.display.set_mode((320, 180), flags)
    clock = pygame.time.Clock()
    sprites = pygame.sprite.Group(Player((160, 90)))

    frame, running = 0, True
    while running:
        dt = min(clock.tick(60) / 1000, 0.05)          # clamp stalls (window drag, debugger)
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
        sprites.update(dt, pygame.key.get_pressed())
        screen.fill((18, 18, 28))
        sprites.draw(screen)
        pygame.display.flip()
        frame += 1
        if args.frames and frame >= args.frames:
            if args.shot:
                pygame.image.save(screen, args.shot)
            print(f"RUN OK frames={frame}")
            running = False
    pygame.quit()


class Player(pygame.sprite.Sprite):
    def __init__(self, pos):
        super().__init__()
        self.image = pygame.Surface((14, 14), pygame.SRCALPHA)
        pygame.draw.circle(self.image, "#ffbc55", (7, 7), 7)
        pygame.draw.circle(self.image, "#233041", (9, 5), 2)
        self.rect = self.image.get_frect(center=pos)   # FRect keeps sub-pixel positions
        self.speed = 120                               # pixels per second

    def update(self, dt, keys):
        move = pygame.Vector2(keys[pygame.K_RIGHT] - keys[pygame.K_LEFT],
                              keys[pygame.K_DOWN] - keys[pygame.K_UP])
        if move.length_squared():                      # zero vectors cannot be scaled
            move.scale_to_length(self.speed * dt)      # same speed on diagonals
        self.rect.move_ip(move)
        self.rect.clamp_ip(pygame.display.get_surface().get_rect())


if __name__ == "__main__":
    main()
```

Use `KEYDOWN` / `MOUSEBUTTONDOWN` events for one-off actions (jump, pause, click) and
`key.get_pressed()` for held movement. `pygame.SCALED` draws a small logical screen into a
larger window (handy for pixel art) and scales mouse events back to logical coordinates;
the docs still call it experimental.

## The check to run

```sh
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy python -m unittest -v
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy python main.py --frames 120 --shot frame.png
```

A unit test sets the same variables before `import pygame`, calls `pygame.init()` and
`pygame.display.set_mode((1, 1))` in `setUp` (so `convert_alpha()` works), feeds a fake key
snapshot and asserts on positions after a fixed number of `update(1 / 60, keys)` calls. The
PNG has the logical size (320×180 here), not the scaled window size. The dummy run proves
that the loop, loading and drawing work; it cannot show frame pacing or how input feels.

## Gotchas

- **Window freezes or shows "not responding"** → the event queue is not drained every frame.
  Call `pygame.event.get()` (or `pygame.event.pump()`) once per frame, including in menus and
  loading screens.
- **Game runs faster on a faster machine** → movement per frame instead of per second. Scale
  by `dt` from `clock.tick()`.
- **Objects jump or pass through walls after a window drag or a breakpoint** → the next
  `clock.tick()` returns the whole stall. Clamp it: `min(clock.tick(60) / 1000, 0.05)`.
- **Slow movement gets stuck or jitters** → `Rect` stores integers and truncates each
  update (`rect.x += 0.5` never moves). Use `get_frect()` / `FRect` (pygame-ce; groups
  and collision accept it) or keep a `Vector2` position and assign `rect.center` from it.
- **`ValueError: Can't normalize Vector of length zero`** (or `Cannot scale a vector with
  zero length`) → `normalize()` / `scale_to_length()` ran with no keys held. Check
  `length_squared()` first.
- **`pygame.error: No convert format has been set`** → `convert()` / `convert_alpha()` ran
  before `display.set_mode()`. Load images after opening the window.
- **Blits are slow** → images were never converted. Convert each one once at load.
- **`pygame.error: mixer not initialized`** on a server, in CI or on a machine without
  sound → `pygame.init()` does not raise when a module fails; it returns `(passed,
  failed)` and leaves the mixer off. Set `SDL_AUDIODRIVER=dummy` for headless runs, or check
  `pygame.mixer.get_init()` and skip audio.
- **Text rendering eats the frame budget** → `font.render` every frame. Cache the surface
  and re-render only when the string changes.
- **`import pygame` gives the wrong version, or `module 'pygame' has no attribute
  'version'`** → `pygame` and `pygame-ce` were both installed into one environment: they
  share the `pygame` folder, the last install wins, and removing either breaks the other.
  Try a clean virtual environment with only the intended package before changing the existing one.
- **Nothing appears** → no `display.flip()`, or `screen.fill()` runs after the drawing.
  Draw back to front: background, world, sprites, HUD.

## References

- Read `references/sprites-and-collision.md` when the game needs more than one `Group`:
  `GroupSingle` and `LayeredUpdates` z-order, circle and mask (pixel-perfect) collision,
  spritesheet slicing, frame animation, sound effects and music, and cached text.

## Related skills

- `input-systems`, `save-systems` — engine-neutral rebinding and persistence.
- `platformer`, `roguelike` — genre rules that bind to this loop.
- `love2d-core` — the same loop in LÖVE; `bevy-ecs` — when a project outgrows pygame.

## Version notes

Loop and movement tested on 2026-12-14.

- pygame-ce 2.5.8 (released 2026-08-09) is the latest release; it needs Python 3.10+ and
  ships wheels for CPython 3.10 to 3.15 and PyPy 3.11. It bundles SDL 2.32.10.
- Legacy pygame's latest release is 2.6.1 (2024-09-29). Its wheels stop at CPython 3.13, so
  on Python 3.14 and newer `pip install pygame` falls back to building the source archive.
- The standalone example uses pygame-ce 2.5.8. Tests cover movement, invalid frame counts
  and a PNG captured with SDL dummy drivers.
- Sources: [pygame-ce on PyPI](https://pypi.org/project/pygame-ce/),
  [pygame-ce releases](https://github.com/pygame-community/pygame-ce/releases),
  [pygame-ce docs](https://pyga.me/docs/), [pygame on PyPI](https://pypi.org/project/pygame/).


## Skill: `roblox-characters`
*Source: awesome-gamedev-agent-skills-main*

# Roblox characters

A `Player` is the durable identity; each `Character` is a replaceable session with its own
references, connections, animation tracks, and cleanup. Most character bugs are one character's
state leaking into the next.

## Workflow

1. **Read the character contract.** Avatar Settings (rig type, movement system), `StarterCharacter`,
   `StarterCharacterScripts`, `Players.CharacterAutoLoads`, `Workspace.PlayerCharacterDestroyBehavior`,
   the existing Animate or controller scripts, tools, tags, and collision groups. Extend what is
   there; do not add a second controller.
2. **Separate scopes.** Player-scope state survives respawn; character-scope state does not. Put
   each character's connections, tracks, and temporary instances in one cleanup scope.
3. **Bind existing and future characters.** Connect `CharacterAdded`, then bind `player.Character`
   if it already exists. On the server, do this for players already in `Players:GetPlayers()`.
4. **Resolve parts defensively.** `WaitForChild` with a timeout for `Humanoid`, the root part, and
   `Animator`; after every yield, check the character is still the current one before acting.
5. **Choose one movement owner per state.** Standard avatars use Humanoid movement or the
   Character Controller Library. Physical mechanics (dash, knockback, grapple) use an impulse or a
   constraint for their duration and hand control back cleanly.
6. **Own animation lifecycle.** Load through the rig's `Animator`, keep tracks and marker
   connections in the character scope, and stop them on cleanup. Markers drive presentation; any
   gameplay effect they trigger is validated on the server.
7. **Run the lifecycle check.** With the Studio MCP server connected, start play, respawn the
   player several times from `execute_luau` on the `Server` datamodel
   (`for _ = 1, 5 do player:LoadCharacterAsync() task.wait(1) end`), then read
   `get_console_output`: expect no errors and exactly one setup log per spawn. Without MCP, ask the
   user to reset five times in Test and once with two players in Server & Clients, and to report
   duplicated logs, stuck animations, or errors.

## Pattern: replaceable character scope

```lua
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local generation = 0
local connections: {RBXScriptConnection} = {}
local currentCharacter: Model? = nil

local function clearCharacter()
    generation += 1
    for _, connection in connections do connection:Disconnect() end
    table.clear(connections)
    currentCharacter = nil
end

local function bindCharacter(character: Model)
    -- Guard before teardown: a stale call must not clear a binding that is already current.
    if player.Character ~= character or currentCharacter == character then return end
    clearCharacter()
    currentCharacter = character
    local thisGeneration = generation
    local humanoid = character:WaitForChild("Humanoid", 10)
    local root = character:WaitForChild("HumanoidRootPart", 10)
    -- A respawn during WaitForChild bumps generation and makes this call stale.
    if not humanoid or not root or generation ~= thisGeneration then return end

    table.insert(connections, humanoid.Died:Connect(function()
        if generation ~= thisGeneration then return end
        setCharacterUiEnabled(false)
    end))
    attachCurrentCharacterSystems(character, humanoid, root)
end

player.CharacterRemoving:Connect(function(character)
    if currentCharacter == character then clearCharacter() end
end)
player.CharacterAdded:Connect(bindCharacter)
if player.Character then task.defer(bindCharacter, player.Character) end
```

Use the project's cleanup utility when one exists rather than introducing a framework for three
connections. Server systems repeat this binding per `Player` and clear player-scope tables on
`PlayerRemoving`.

## Pattern: animation through Animator and markers

```lua
local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://1234567890"
local track = animator:LoadAnimation(animation)
local markerConnection = track:GetMarkerReachedSignal("Commit"):Connect(function(parameter)
    playLocalSwingEffect(parameter) -- presentation only; the server validates any hit
end)

track:Play(0.1)
-- On character teardown:
markerConnection:Disconnect()
track:Stop(0.1)
animation:Destroy()
```

Rigs without a `Humanoid` need an `AnimationController` with an `Animator`. `Humanoid:LoadAnimation()`
is deprecated; always load through the `Animator`.

## Movement and rig rules

- If R6 is supported, do not hardcode R15 limb names. Prefer attachments, tags, or a small rig
  adapter; branch on `Humanoid.RigType` only where topology really differs.
- `HumanoidRootPart` is the usual assembly root, not a guarantee for custom models. Write down the
  custom rig contract and validate it at spawn.
- Setting `AssemblyLinearVelocity` is an instant change; use `ApplyImpulse` for one-off pushes and
  a `LinearVelocity` constraint for sustained control (details in `roblox-physics`).
- For new actions such as sprint or rebinding jump, use the Input Action System (`InputContext`,
  `InputAction`, `InputBinding`) instead of raw `UserInputService` hooks. Give your context a higher
  `Priority` (and `Sink`) than the default player contexts so it wins. The default player scripts
  use those contexts only when `Workspace.PlayerScriptsUseInputActionSystem` is on; scripts cannot
  set it, so ask the user to set it to `Enabled` in Properties.
- If the place uses the Character Controller Library (Avatar Settings → Movement → Abilities) or a
  `ControllerManager`, extend its abilities and controllers. Layering `HumanoidStateType` changes
  on top of it fights the library.
- Tools move between `Backpack` and the character on equip. Listen to ancestry and the tool's
  `Equipped`/`Unequipped` events instead of assuming one parent.
- Change appearance with `Humanoid:ApplyDescriptionAsync()` and keep the applied
  `HumanoidDescription` up to date.
- Under Server Authority (`Workspace.AuthorityMode = Server`), gameplay animation runs inside
  bound simulation functions and the client may replace tracks during rollback, so look tracks up
  each frame with `Animator:GetTrackByAnimationId()` instead of caching them. Tools are not fully
  supported there yet; see `roblox-networking`.

## Gotchas

| Symptom | Likely cause | Remedy |
|---|---|---|
| works once, breaks after reset | cached character, Humanoid or root | rebuild per `CharacterAdded`; clear on removal |
| callbacks fire twice after deaths | old character connections survived | character-scoped cleanup plus generation checks |
| memory grows with every respawn | old characters are only unparented, and tables still reference them | clear Instance-keyed tables; check `PlayerCharacterDestroyBehavior` |
| delayed setup edits the wrong rig | async work outlived its spawn | compare current character or generation after every yield |
| animation plays only locally or not at all | wrong Animator, side, or asset permission | inspect the rig's Animator, who loads it, and the asset owner |
| hit marker awards impossible hits | marker trusted as authority | marker for timing; server validates combat state |
| R6 or custom rig errors | R15 names assumed | rig contract and adapter; test every supported rig |
| tool disappears from a system | fixed Backpack or Character parent assumed | handle equip, unequip, and character replacement |
| custom force fights the Humanoid | two controllers own motion | one movement owner per state; restore on exit |

## Resources

- Read `references/lifecycle-and-animation.md` when a system spans respawns, supports several
  rigs, or owns animation and tool resources: server binding, death vs removal, custom-character
  checklist, and the lifecycle stress matrix.

## Related skills

- `roblox-physics`: forces, constraints, assemblies, and network ownership.
- `roblox-networking`: validating character actions and rejecting stale requests.
- `input-systems`: action mapping and responsive movement intent.
- `camera-systems`: cameras that follow a replaceable character.

## Version notes

Last verified: 2026-11-30.

- `Player:LoadCharacter()`, `Humanoid:ApplyDescription()` and `Humanoid:PlayEmote()` are deprecated
  in favour of `LoadCharacterAsync()`, `ApplyDescriptionAsync()` and `PlayEmoteAsync()`.
- The Character Controller Library was announced as released for live experiences in April 2026;
  its docs page still carried a beta note on the verification date. Avatar Settings needs a saved
  or published place.
- `Workspace.PlayerCharacterDestroyBehavior`: since 2026-11-11 `Default` behaves as `Enabled`,
  which destroys the old character right after `CharacterRemoving` handlers run and the `Player`
  5 seconds after `PlayerRemoving` handlers run. `Disabled` is a temporary opt-out that Roblox
  plans to remove; copy what you need from a character before yielding in `CharacterRemoving`.
- To re-check an API: append `.md` to its Creator Hub URL, or start from
  `https://create.roblox.com/docs/llms.txt`.

Sources: `https://create.roblox.com/docs/characters`,
`https://create.roblox.com/docs/animation/using`,
`https://create.roblox.com/docs/characters/character-controller-library`,
`https://create.roblox.com/docs/reference/engine/classes/Player`,
`https://create.roblox.com/docs/reference/engine/classes/Humanoid`,
`https://create.roblox.com/docs/reference/engine/classes/Workspace`,
`https://create.roblox.com/docs/projects/server-authority`,
`https://create.roblox.com/docs/input/input-action-system`,
`https://devforum.roblox.com/t/4975616`,
`https://devforum.roblox.com/t/full-release-the-future-of-character-movement-character-controller-library/4565267`.


## Skill: `roblox-datastores`
*Source: awesome-gamedev-agent-skills-main*

# Roblox DataStores

Persist data across sessions without losing or duplicating it. All DataStore calls are network
requests from server `Script`s; they can fail, be throttled, and race with another server writing
the same key.

## Workflow

1. **Find the existing persistence layer.** Search for `DataStoreService`, `GetDataStore`, and any
   profile or session library before writing new code. If the project already uses one, extend it;
   two systems writing the same key is the most common cause of rollbacks.
2. **Use a test place for Studio work.** Studio reads and writes the same live data as players.
   In a separate published test place, turn on File → Experience Settings → Security → *Enable
   Studio Access to API Services*; without it, requests fail with `StudioAccessToApisNotAllowed`.
3. **Key by `UserId`**, never by name: `"Player_" .. player.UserId`.
4. **Guard every call with `pcall`.** On a failed *load*, mark the session as not loaded and refuse
   to save, so defaults never overwrite real data.
5. **Load on `PlayerAdded`, save on `PlayerRemoving` and in `game:BindToClose`**, plus a periodic
   save (every 60-120 s), never on every value change.
6. **Write with `UpdateAsync` and session ownership.** `UpdateAsync` reads the latest value before
   writing; session ownership (in `references/sessions-and-limits.md`) stops a stale server from
   writing an old snapshot over newer progress.
7. **Use `OrderedDataStore` only for numeric rankings** (leaderboards).
8. **Check before reporting.** Run the static check below and fix every hit. Then, with the Studio
   MCP server connected, API access on in a test place, and the user's MCP Permissions → **Save &
   load data** scopes enabled for that game (`universe-datastores.objects:read`, plus `:update` for
   writes; the agent cannot turn these on), play, change a value, stop, play again, and read it
   back with an uncached read from `execute_luau` on the `Server` datamodel. A `502 … Access
   forbidden` error may mean the scope is off. Without access, check save and rejoin
   behavior with an isolated store double. Make the distinction between a simulated round
   trip and a verified test place clear. Check rate limiting in Team Create.

```bash
# Every DataStore call should sit inside pcall; this lists the lines to inspect by hand.
rg -n ":(GetAsync|SetAsync|UpdateAsync|IncrementAsync|RemoveAsync|GetSortedAsync)\(" src
rg -n "BindToClose" src        # expect at least one save-everyone handler
rg -n ":SetAsync\(" src        # each one on a player profile key needs a reason
```

## Patterns

### Load on join

```lua
local DataStoreService = game:GetService("DataStoreService")
local Players = game:GetService("Players")
local store = DataStoreService:GetDataStore("PlayerData")

local DEFAULT = { Coins = 0, Level = 1 }

Players.PlayerAdded:Connect(function(player)
    local key = "Player_" .. player.UserId
    local ok, data = pcall(function()
        return store:GetAsync(key)
    end)
    if not ok then
        warn("Load failed for", player.UserId, data)  -- network failure, not a new player
        player:SetAttribute("DataLoaded", false)
        return
    end
    player:SetAttribute("DataLoaded", true)
    applyToLeaderstats(player, data or table.clone(DEFAULT))  -- nil means a genuinely new player
end)
```

### Save with UpdateAsync (session ownership still required)

This callback ignores `old`, so on its own it can overwrite newer progress from another server.
Before shipping, add the session check from `references/sessions-and-limits.md` inside the
callback, or use a vetted profile library.

```lua
local function savePlayer(player)
    -- `~= true` also covers a player who left while GetAsync was still in flight.
    if player:GetAttribute("DataLoaded") ~= true then return end
    local key = "Player_" .. player.UserId
    local newData = gatherDataFor(player)    -- plain, JSON-serializable table

    local ok, err = pcall(function()
        store:UpdateAsync(key, function(old)
            -- Must not yield and may run more than once. Return nil to cancel the write
            -- when this session no longer owns the key.
            return newData
        end)
    end)
    if not ok then warn("Save failed for", player.UserId, err) end
end
```

### Save on leave and on shutdown

```lua
Players.PlayerRemoving:Connect(savePlayer)

game:BindToClose(function()
    local players = Players:GetPlayers()
    local remaining = #players
    for _, player in players do
        task.spawn(function()
            savePlayer(player)
            remaining -= 1
        end)
    end
    while remaining > 0 do task.wait() end  -- the server waits at most 30 s in total
end)
```

### Retry only what is safe to repeat

```lua
local function withRetry(fn, attempts)
    attempts = attempts or 3
    for i = 1, attempts do
        local ok, result = pcall(fn)
        if ok then return true, result end
        if i < attempts then task.wait(2 ^ i + math.random()) end  -- jitter: servers don't retry in step
    end
    return false
end
```

A failed write does not prove the write did not happen; the server may only have missed the
response. Re-running an `UpdateAsync` that writes the full state is harmless; re-running
`IncrementAsync` can add twice. When the outcome matters, confirm with an uncached read
(`DataStoreGetOptions` with `UseCache = false`) before retrying.

### Teleports: keep the session open until the player leaves

Don't save and release before `TeleportAsync`. Let `PlayerRemoving` do the final save and unlock, and
let the destination wait for the lock when it loads. A teleport can throw, fire `TeleportInitFailed`
later, or fail without either. In all three cases the player is still here and earning, and an open
session needs no recovery.

- Handle one teleport per player at a time, with one attempt limit for thrown errors and events
  together. Give up after about a minute without an answer.
- For a private server set `TeleportOptions.ReservedServerId` to a GUID you generate. Servers that use
  the same ID send their players to the same server. `ReserveServerAsync` and access codes are
  deprecated.
- `TeleportAsync` runs in Studio's **Test** and **Team Test** modes, but not in Server & Clients.

### Leaderboard with OrderedDataStore

```lua
local board = DataStoreService:GetOrderedDataStore("Coins")
pcall(function() board:SetAsync("Player_" .. player.UserId, coins) end)  -- on change, throttled

local ok, pages = pcall(function()
    return board:GetSortedAsync(false, 10)   -- false = descending, highest first
end)
if ok then
    for rank, entry in pages:GetCurrentPage() do
        print(rank, entry.key, entry.value)
    end
end
```

Values must be integers. For a few specific players (friends, a party), `BatchGetAsync(keys)`
reads up to 100 keys in one request instead of paging the whole board.

## Gotchas

- **Defaults saved over real data.** A failed load treated as "new player" wipes progress on the
  next save. Gate saves on "load succeeded", not on "load did not fail".
- **`SetAsync` races between servers.** During a teleport or fast rejoin two servers can hold the
  same player; the last blind write wins. Use `UpdateAsync` with session ownership.
- **Yields or side effects inside the `UpdateAsync` callback.** The callback cannot yield, and
  Roblox re-runs it when another server changed the key first, so granting items, firing remotes
  or incrementing counters inside it can happen twice. Act after the call returns.
- **No `BindToClose` save.** Players in the server at shutdown lose everything since the last
  periodic save.
- **Reading the Player after a yield in `PlayerRemoving`.** Since 2026-11-11 the server destroys
  the Player 5 seconds after `PlayerRemoving` handlers run. Read every value you save before the
  first yield.
- **Saving on every change.** Throttling queues requests and then drops them with 301-306 errors.
  Coalesce changes and save on a timer and on leave.
- **Stale reads.** `GetAsync` caches a key for about four seconds after the first read, so an
  immediate re-read after a write may return the old value.
- **Non-serializable values.** Only JSON-like data persists: numbers, strings, booleans, and tables
  with string or sequential number keys. Convert `Vector3`, `CFrame`, `Color3` and Instances to
  plain tables first.
- **Metadata and UserIds cleared on write.** Once a key has metadata or UserIds, every write must
  supply them again or they are removed.
- **`DataStoreKeyInfo` is nil for ordered stores.** They have no versioning or metadata; use a
  regular `DataStore` when you need those.
- **Temporary cross-server state.** Matchmaking and per-round data belong in `MemoryStoreService`, not
  DataStores. Keep waiting players in a hash map record changed with `UpdateAsync`; a
  `MemoryStoreQueue` can't remove or refresh one entry, so people who cancel still get matched.

## Resources

- Read `references/sessions-and-limits.md` before shipping save code or when debugging rollbacks,
  duplication, or throttling: session locking, versioning and metadata, pagination, request
  budgets, storage limits, Right to be Forgotten, and Open Cloud.

## Related skills

- `roblox-luau`: services, events, and the server/client model.
- `roblox-simulator-economy`: repairing loaded values and offline earnings.
- `save-systems`: engine-neutral serialization, slots, and migration.

## Version notes

Last verified: 2026-11-30; the teleport section 2026-12-27.

- `ReservedServerId` was added in October 2026 and `TeleportAsync` in Studio tests in November 2026.
- Since 2026-07-29, in-game and Open Cloud requests share one per-experience budget per request
  type: 300 per minute plus a per-CCU multiplier (reads 40, writes 20, lists 2 for standard and
  ordered stores). `UpdateAsync` spends from both read and write. Per-server limits still apply.
- Storage limit per experience: 500 MB + 1 MB per lifetime user, measured on the compressed latest
  version of each key.
- Per key: about 25 MB per minute of reads and 4 MB per minute of writes. Value size: 4,194,304
  characters. Key, store and scope names: 50 characters.
- `BindToClose` handlers get 30 seconds in total. Studio Run mode uses its own lower static
  limits; test rate limits in Team Create.
- Automated Right to be Forgotten processing for data stores was in beta during 2026; check its
  status before relying on it.

Sources: `https://create.roblox.com/docs/cloud-services/data-stores`,
`https://create.roblox.com/docs/cloud-services/data-stores/error-codes-and-limits`,
`https://create.roblox.com/docs/reference/engine/classes/GlobalDataStore`,
`https://create.roblox.com/docs/reference/engine/classes/DataModel` (BindToClose),
`https://devforum.roblox.com/t/unifying-data-stores-open-cloud-and-game-apis-and-increasing-storage-limits/4739240`,
`https://create.roblox.com/docs/studio/mcp-open-cloud`,
`https://create.roblox.com/docs/projects/teleport`,
`https://create.roblox.com/docs/reference/engine/classes/TeleportOptions`,
`https://create.roblox.com/docs/cloud-services/memory-stores/queue`,
`https://devforum.roblox.com/t/4975616`.


## Skill: `roblox-luau`
*Source: awesome-gamedev-agent-skills-main*

# Roblox Luau scripting

Write Luau that runs in the right place, cleans up after itself, and passes static checks before
anyone presses Play. Remote events appear here only as basic mechanics; contract design and
validation belong to `roblox-networking`.

## Workflow

1. **Read the project setup first.** Rojo `*.project.json`, `selene.toml`, `.luaurc`, Wally or
   pesde manifests, and the place's `Workspace.SignalBehavior` and `LuauTypeCheckMode`. Follow the
   existing module layout and naming instead of inventing a new one.
2. **Decide where the code runs** (table below). Check `RunContext` on any `Script` before
   assuming it is server code.
3. **Get services with `game:GetService("Name")`** at the top of the file, not by indexing `game`.
4. **Create Instances deliberately.** Set properties, then `Parent` last, so the Instance
   replicates once in its final state and change handlers do not fire for every property.
5. **Own every connection.** Store what `:Connect` returns and disconnect it with the object or
   screen that created it; use `:Once` for one-shot handlers.
6. **Share code through ModuleScripts.** A module runs once per context (server, and each client
   separately) and `require` returns the cached result, so module-level state is per context, never
   shared between server and client.
7. **Check before reporting.** Run the project's static tools (below). With the Studio MCP server
   connected, `start_stop_play`, exercise the change with `execute_luau` on the matching datamodel,
   then read `get_console_output` and report any new error or warning. Without it, run available
   offline tests and identify any client or server behavior that still needs Play mode.

### Static checks the agent can run

```bash
selene .                                      # root selene.toml needs std = "roblox"
rojo sourcemap default.project.json --output sourcemap.json
luau-lsp analyze --sourcemap=sourcemap.json src   # add Roblox type definitions; see --help
```

Run only the tools the project already uses. Studio Script Sync projects may not have a sourcemap.

## Where code runs

| Container | Runs | Use for |
|---|---|---|
| `ServerScriptService` | server `Script`s | authoritative logic; never replicated |
| `ServerStorage` | not run; server-only storage | assets and data clients must not see |
| `ReplicatedStorage` | `Script` with `RunContext = Client` runs here on clients | remotes, shared modules and assets |
| `StarterPlayerScripts` | `LocalScript`, once per player | persistent client systems |
| `StarterCharacterScripts` | `LocalScript`, once per character | per-character client logic |
| `StarterGui` | `LocalScript` in UI, cloned to `PlayerGui` | UI behavior |

A `LocalScript` in `Workspace` (outside the player's character) or `ServerScriptService` never runs.
A `Script` with `RunContext = Client` inside a `Starter*` container runs twice (the original and the
clone), so keep those in `ReplicatedStorage`.

## Patterns

### Server Script: per-player setup that also covers early joiners

```lua
-- ServerScriptService/Leaderboard.server.luau
local Players = game:GetService("Players")

local function onPlayerAdded(player: Player)
    local stats = Instance.new("Folder")
    stats.Name = "leaderstats"          -- this exact name shows on the default leaderboard
    local coins = Instance.new("IntValue")
    coins.Name = "Coins"
    coins.Parent = stats
    stats.Parent = player               -- parent last
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do  -- players who joined before this script connected
    task.spawn(onPlayerAdded, player)
end
```

### Connection owned by its object

```lua
local touchedOnce: {[Humanoid]: boolean} = {}
local connection = part.Touched:Connect(function(hit: BasePart)
    local humanoid = hit.Parent and hit.Parent:FindFirstChildOfClass("Humanoid")
    if not humanoid or touchedOnce[humanoid] then return end
    touchedOnce[humanoid] = true
    humanoid:TakeDamage(10)
    task.delay(1, function() touchedOnce[humanoid] = nil end)
end)
part.Destroying:Once(function() connection:Disconnect() end)
```

A single shared `debounce` boolean blocks every other player while one is touching; key it by the
thing being debounced.

### Basic remote mechanics

```lua
-- LocalScript: request only. The client can send anything.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local buyItem = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("BuyItem")
buyButton.Activated:Connect(function() buyItem:FireServer("sword") end)
```

```lua
-- Script: the server looks up the price and decides.
local PRICES = { sword = 100, shield = 75 }
buyItem.OnServerEvent:Connect(function(player: Player, itemId: unknown)
    if type(itemId) ~= "string" then return end
    local price = PRICES[itemId]
    local leaderstats = player:FindFirstChild("leaderstats")
    local coins = leaderstats and leaderstats:FindFirstChild("Coins")
    if not price or not coins or not coins:IsA("IntValue") or coins.Value < price then return end
    coins.Value -= price
    grantItem(player, itemId)
end)
```

Rate limits, Instance arguments, yields inside handlers, and multi-client testing: `roblox-networking`.

### Frame loop and shared module

```lua
local RunService = game:GetService("RunService")
RunService.Heartbeat:Connect(function(dt: number)   -- after physics, every frame
    spinner.CFrame *= CFrame.Angles(0, math.rad(90) * dt, 0)
end)
```

```lua
-- ReplicatedStorage/Shared/GameConfig (ModuleScript)
local GameConfig = table.freeze({
    MaxHealth = 100,
    WeaponDamage = table.freeze({ sword = 25, bow = 15 }),
})
return GameConfig
```

Freezing shared config turns an accidental write into an immediate error instead of a silent
per-context divergence.

## Gotchas

- **Deferred events change ordering.** When `Workspace.SignalBehavior` is `Deferred` (forced by
  Server Authority, and the planned future default), handlers run at the next resumption point,
  not inside the call that fired them. Code that sets a property and expects its `Changed` handler
  to have run on the next line breaks, and a handler may see an Instance that was already
  destroyed. Read state inside the handler and check `instance.Parent` before using it.
- **`nil` on the client right after join.** Replication and streaming deliver objects over time.
  Use `WaitForChild` (with a timeout for optional content) on the client; on the server, objects
  you created exist immediately.
- **Legacy globals.** `wait()`, `spawn()` and `delay()` are throttled legacy scheduling; use
  `task.wait`, `task.spawn`, `task.defer`, `task.delay`.
- **`type` vs `typeof`.** `type(v)` cannot tell Roblox types apart (an Instance and a CFrame both
  report `"userdata"`); use `typeof(v)` to get `"Instance"`, `"CFrame"` and so on.
- **Superseded `Async` methods.** Many engine methods now have `...Async` replacements (for example
  `Player:LoadCharacterAsync()`, `Humanoid:ApplyDescriptionAsync()`). Check the API page before
  using an older name in new code.
- **`BindableEvent` is not a security boundary.** It only works inside one machine (server to
  server, or client to client) and never replaces a remote.
- **Type warnings depend on the solver.** Triage them against the solver and mode the place
  actually uses (`Workspace.UseNewLuauTypeSolver`, `Workspace.LuauTypeCheckMode`, or a
  `--!strict` / `--!nonstrict` comment), not against older behavior.

## Resources

- Read `references/client-server.md` when you need the replication timing details,
  `WaitForChild` behavior, Bindables, Attributes and CollectionService tags, or Studio test modes.

## Related skills

- `roblox-networking`: remote contracts, validation, rate limits, replication, Server Authority.
- `roblox-datastores`: persistence (server only).
- `roblox-studio-workflow`: editing an existing place, Studio MCP, and test evidence.
- `save-systems`, `input-systems`, `game-ai`: engine-neutral patterns to implement in Luau.

## Version notes

Roblox API notes verified 2026-11-30. Local tool versions checked 2026-12-14.

- Luau's New Type Solver reached general release in November 2025 for nocheck and non-strict
  scripts. Strict-mode places opt in with `Workspace.UseNewLuauTypeSolver = Enabled`;
  `Workspace.LuauTypeCheckMode` sets the default mode. The checker runs at edit time only.
- `SignalBehavior.Default` currently behaves as `Immediate`; Roblox states it will become
  `Deferred`.
- `Player:LoadCharacter()` is deprecated in favour of `LoadCharacterAsync()`.
- Tool versions checked: Rojo 7.7.1, selene 0.33.0, luau-lsp 1.71.0, Luau 0.750.
- [selene 0.33.0](https://github.com/Kampfkarren/selene/releases/tag/0.33.0) parses
  `while local` and `while const`. For a syntax error confined to lint, check the parser version.
- [luau-lsp 1.71.0](https://github.com/JohnnyMorganz/luau-lsp/releases/tag/1.71.0)
  switched `analyze` to the new solver by default. Check pinned CI and Studio settings
  before changing code to silence a new diagnostic. Compare with
  `--flag:LuauSolverV2=false` if reproducing an older solver's result.
- To re-check an API: append `.md` to its Creator Hub URL, or start from
  `https://create.roblox.com/docs/llms.txt`.

Sources: `https://create.roblox.com/docs/reference/engine/classes/Workspace`,
`https://create.roblox.com/docs/reference/engine/enums/SignalBehavior`,
`https://create.roblox.com/docs/scripting/events/deferred`,
`https://create.roblox.com/docs/reference/engine/classes/Player`,
`https://devforum.roblox.com/t/general-release-luau%E2%80%99s-new-type-solver/4084991`,
GitHub releases for rojo-rbx/rojo, Kampfkarren/selene, JohnnyMorganz/luau-lsp, luau-lang/luau.


## Skill: `roblox-networking`
*Source: awesome-gamedev-agent-skills-main*

# Roblox networking

The server decides authoritative state; clients send input or intent. This skill owns the request
contract across that boundary: what is sent, who validates it, who receives the result, and how it
is tested with more than one client.

## Workflow

1. **Inventory the existing protocol.** Find every remote and both endpoints before adding one:
   `rg -n "OnServerEvent|OnServerInvoke|OnClientEvent|InvokeClient|FireAllClients" src`
   (or the Studio MCP `script_grep` tool). For each, note direction, sender, payload, frequency,
   validation, and consumers. Reuse the canonical remote folder; a duplicate remote created because
   discovery was skipped usually means two handlers apply the same action.
2. **Classify each message.** Client request, server fact, or ephemeral cosmetic sample. Pick
   reliable event, unreliable event, or request/response from that, not from convenience.
3. **Minimize the payload.** Send stable IDs and intent. Never send a price, damage, ownership
   result, arbitrary path, or any outcome the server can derive.
4. **Validate in layers, cheapest first.** Rate budget, type/shape/finiteness, allowlisted value,
   Instance class and ancestry, player permission and state, distance or line of sight, cooldown.
   Only then do expensive work.
5. **Apply on the server.** The server resolves targets and mutates health, inventory, currency,
   cooldowns, and progression. Client checks are UX only.
6. **Replicate narrowly.** `FireClient` for private or local facts; broadcast only shared facts.
   Replicated properties are already a state channel, so do not mirror them through remotes.
7. **Handle time and lifecycle.** Requests arrive after death, respawn, streaming changes, or
   disconnect. Resolve the current character during handling and clear per-player tables on
   `PlayerRemoving`.
8. **Run the abuse matrix and capture Output from every side.** With the Studio MCP server
   connected (`list_roblox_studios` returns a place), start play with `start_stop_play`, drive the
   pure validator from `execute_luau` on the `Server` datamodel with valid, malformed, NaN, wrong
   Instance and burst inputs, then read `get_console_output`. The solo client cannot prove
   targeted delivery. Check Server & Clients with two players if available. Observe which
   client received each message. If Studio access is limited, test the routing logic in
   isolation and identify which server and client checks remain unverified.

## Choose the transport

| Primitive | Use | Do not use |
|---|---|---|
| `RemoteEvent` | ordered, reliable one-way requests and facts | continuous samples where newer replaces older |
| `UnreliableRemoteEvent` | ephemeral cosmetic or continuous state that tolerates loss and reordering | purchases, damage, inventory, one-shot transitions |
| `RemoteFunction` | bounded client-to-server query that truly needs a reply | server-to-client invocation, long work, ordinary commands |

Never `InvokeClient` from the server: a client that errors makes the server error, a client that
leaves makes it throw, and a client that never returns makes it yield forever. Use `FireClient`
plus a separate response event.

Delivery rules that change handler design (per connection, per direction):

- `RemoteEvent` messages arrive in send order, even across different `RemoteEvent`s, but order
  covers when each handler *starts*. A handler that yields (`task.wait`, `WaitForChild`, a
  DataStore call) lets the next message from the same player start before it resumes, so
  check-then-yield-then-apply code can approve two requests. Claim the cooldown or mark the
  request in progress before the first yield.
- A client firing a `RemoteEvent` faster than the throttle is delayed, not dropped; the backlog
  still arrives. `UnreliableRemoteEvent` traffic over the throttle or size cap, or with no handler
  connected, is discarded.
- Messages sent before a handler connects are queued (bounded) for `RemoteEvent`s and
  `RemoteFunction`s. There is no ordering guarantee between a `RemoteFunction` and a
  `RemoteEvent`; use one remote type or your own sequence number when order matters.
- The client-to-server throttle is shared by every remote of the same type in the experience, so a
  legitimate player sending per-frame reliable events hits it before any attacker does.

## Pattern: validate before resolving gameplay

```lua
-- ServerScriptService/CombatRequests.server.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local attack = ReplicatedStorage.Remotes.Attack
local lastRequest: {[Player]: number} = {}
local RANGE = 12
local COOLDOWN = 0.25

attack.OnServerEvent:Connect(function(player: Player, target: unknown)
    local now = Workspace:GetServerTimeNow()
    if now - (lastRequest[player] or -math.huge) < COOLDOWN then return end
    lastRequest[player] = now

    if typeof(target) ~= "Instance" or not target:IsA("Model") then return end
    if not target:IsDescendantOf(Workspace.Characters) then return end
    local targetHumanoid = target:FindFirstChildOfClass("Humanoid")
    local targetRoot = target:FindFirstChild("HumanoidRootPart")
    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not targetHumanoid or not targetRoot or not root or not humanoid then return end
    if humanoid.Health <= 0 or targetHumanoid.Health <= 0 then return end
    if (root.Position - targetRoot.Position).Magnitude > RANGE then return end
    if not serverCombatStateAllowsAttack(player, now) then return end

    targetHumanoid:TakeDamage(serverDamageFor(player))
end)

Players.PlayerRemoving:Connect(function(player)
    lastRequest[player] = nil
end)
```

One distance check is not security. A real melee system also needs server-known attack windows,
shape or line-of-sight checks, team rules, and a lag policy.

**Hit validation for ranged weapons.** The client may report "I fired at time T toward D". The
server rebuilds the shot from server-known state: muzzle origin near the server's character
position, fire rate from the weapon's cooldown, ammo, and a direction within a tolerance of the
claim. Then the server runs its own raycast (query API in `roblox-physics`). Decide the lag policy
explicitly: either accept hits within a bounded rewind window using recorded target positions, or
accept only what the server sees now. Never accept the client's hit `Instance` or hit position as
the result.

## Pattern: token bucket at the boundary

```lua
type Bucket = {tokens: number, updatedAt: number}
local buckets: {[Player]: Bucket} = {}
local CAPACITY, REFILL_PER_SECOND = 6, 3

local function consume(player: Player, cost: number): boolean
    local now = os.clock()
    local bucket = buckets[player] or {tokens = CAPACITY, updatedAt = now}
    bucket.tokens = math.min(CAPACITY,
        bucket.tokens + (now - bucket.updatedAt) * REFILL_PER_SECOND)
    bucket.updatedAt = now
    if bucket.tokens < cost then buckets[player] = bucket; return false end
    bucket.tokens -= cost
    buckets[player] = bucket
    return true
end
```

Assign cost by server impact. Reject cheaply before DataStore calls, cloning, raycasts, or broad
replication. Log aggregate abuse signals, not one warning per rejected packet. Clear the bucket on
`PlayerRemoving`.

## Replication, streaming, and prediction

- With instance streaming, a valid server Instance may not exist on a client. Send a stable ID and
  tolerate absence; do not wait forever for optional streamed content.
- Make each unreliable sample self-contained and add a sequence number or timestamp so receivers
  drop older arrivals. Never split one required transition across several unreliable messages.
- Without Server Authority, predict only latency-sensitive, reversible presentation. Tag client
  commands with a sequence ID; the server returns authoritative state plus an acknowledgement and
  the client corrects smoothly. Prediction never awards damage, currency, inventory, or progression.
- Network ownership makes a client responsive but lets it influence physics. Ownership is not
  authorization: validate consequences on the server.

## Places that use Server Authority

Read `Workspace.AuthorityMode` first (Properties panel, the place file, or `execute_luau`). When it
is `Server`, the engine supplies client prediction, rollback, and resimulation, and gameplay
objects can stay server-owned without input lag. Work with it instead of building a parallel
scheme:

- Put core gameplay in a ModuleScript required by both a server `Script` and a client
  `LocalScript`, with logic in `RunService:BindToSimulation()` callbacks. Only members labelled
  *Simulation Access* work there. Use `time()` (synchronized and rewound during resimulation), not
  `os.clock()`, `tick()`, or `os.time()`.
- Send simulation-affecting input through `InputAction`s (their `InputContext` must sit under the
  owning `Player`), not `UserInputService` events. Keep synchronized custom state in Attributes on
  predicted instances and write them only inside bound functions.
- `Destroy()` and reparenting are not allowed inside bound functions. Record the intent in an
  Attribute and remove the instance in a server `PostSimulation` connection. `Humanoid:EquipTool()`
  is not simulation-safe either, so equippable items are welded Models tracked by an Attribute.
- Remotes still carry discrete facts and requests, but they are not ordered with property and
  attribute replication. Play effects and sounds from a client `RunService.PreRender` connection
  (the replacement for `RenderStepped`) reading simulation results, so a mispredicted frame does
  not trigger them twice, and make them undoable.
- `RunService:SetPredictionMode()` (client-only) forces prediction per instance, and
  `RunService:GetPredictionStatus()` shows what is predicted. Test with Studio's Network Simulator
  (latency, jitter, loss).

Server Authority is a project-wide migration. Do not switch `AuthorityMode` on an existing place as
a side effect of another task; report it as an option instead.

## Gotchas

| Symptom | Likely cause | Remedy |
|---|---|---|
| exploiter chooses damage or price | outcome accepted from client | send intent or ID; derive and apply on server |
| arbitrary object can be deleted | only `typeof(x) == "Instance"` checked | validate class, ancestry, ownership, state, and an allowlisted operation |
| server stalls on one player | server calls `InvokeClient` | replace with events |
| honest player is throttled | per-frame reliable messages | lower rate, rely on replication, batch, or use unreliable cosmetics |
| old packet reverses a newer effect | unreliable samples treated as commands | version samples; use a reliable event for transitions |
| remote breaks after respawn | cached character or root | resolve the current character in the handler; reject stale state |
| private data leaks | `FireAllClients` by default | `FireClient` with a minimal payload |
| distance check bypassed | client-owned part moved near target | server-own critical parts; validate with server-observed state |
| one cooldown lets two requests through | handler yields between check and apply | claim cooldown or in-progress state before the first yield |
| effect plays twice under Server Authority | effect triggered inside resimulated code | trigger from `PreRender` (replaces `RenderStepped`) reading simulation state |
| "lag" report | could be frame time, not network | check the MicroProfiler (or Studio's `rbx-perf-profiling` skill) before redesigning remotes |

## Resources

- Read `references/validation-and-testing.md` when writing or changing a remote contract, or
  investigating an exploit or desync: payload rules, validation order, and the full multi-client
  abuse matrix.

## Related skills

- `roblox-luau`: execution locations and basic remote mechanics.
- `roblox-characters`: respawn-safe character resolution.
- `roblox-physics`: raycast and overlap APIs, network ownership mechanics.
- `roblox-studio-workflow`: Server & Clients testing, Studio MCP, and honest evidence.

## Version notes

Last verified: 2026-11-30.

- `UnreliableRemoteEvent` payloads over 1,000 bytes are dropped; Studio Output reports the overage.
- Client-to-server throttle: about 500 requests per second per client, shared by all remotes of the
  same type (`RemoteEvent` and `UnreliableRemoteEvent` each have their own pool).
- Server Authority reached full release in July 2026 (opt-in). Setting `AuthorityMode = Server`
  also requires next-generation replication, `PlayerScriptsUseInputActionSystem`, deferred
  `SignalBehavior`, `UseFixedSimulation`, and `StreamingEnabled`. The release stopped synchronizing
  the Camera `InputAction`; use `Player:GetCameraState()`. Replicated attributes on predicted
  instances: the first 64 per instance, names and string values up to 50 characters. Tools are not
  fully supported yet.
- Studio's Network Simulator is part of the Device Simulator toolbar (Test → Device Simulator),
  out of beta since 2026-10-16.
- To re-check: append `.md` to any Creator Hub docs URL, or start from
  `https://create.roblox.com/docs/llms.txt`. With Studio MCP connected, `http_get` and the
  built-in `rbx-docs-search` skill fetch the same pages.

Sources: `https://create.roblox.com/docs/scripting/events/remote`,
`https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent`,
`https://create.roblox.com/docs/projects/server-authority`,
`https://create.roblox.com/docs/scripting/security/client-server-boundary`,
`https://create.roblox.com/docs/physics/network-ownership`,
`https://create.roblox.com/docs/studio/testing-modes`,
`https://devforum.roblox.com/t/full-release-ship-fair-and-competitive-games-with-server-authority/4727993`,
`https://create.roblox.com/docs/reference/engine/classes/RunService`.


## Skill: `roblox-physics`
*Source: awesome-gamedev-agent-skills-main*

# Roblox physics

Simulation, character control, hit detection and visual-only motion are different jobs. Pick the
mechanism first, then the API. Whether a hit counts is a server validation decision owned by
`roblox-networking`; this skill supplies the queries it uses.

## Decide the mechanism

| Goal | Mechanism |
|---|---|
| sustained physical interaction | unanchored assembly plus modern constraints or forces |
| one-off physical change | `ApplyImpulse` / `ApplyAngularImpulse` |
| kinematic platform or path | scripted pivot or CFrame with an explicit passenger policy |
| character locomotion | Humanoid or Character Controller Library (`roblox-characters`) |
| hit test | server raycast, shapecast, or overlap with explicit filters |
| cosmetic trail or recoil | local visual motion; no gameplay authority |

## Workflow

1. **Inspect the mechanism.** In Studio, turn on the assembly, constraint and network-owner
   visualizations; or read `part.AssemblyRootPart`, `part.AssemblyMass`, `part.Anchored` and
   `part:GetNetworkOwner()` from code. Identify the assembly root and who should own it.
2. **Write the interaction policy.** A collision-group matrix, then `CanCollide`, `CanTouch` and
   `CanQuery` decided separately per role. Register groups once with
   `Workspace:RegisterCollisionGroup()` and `CollisionGroupSetCollidable()` (or the Collision
   Groups editor), from a single script so assignment never races registration.
3. **Choose simulation or query.** A ray for a line, a shapecast for a moving volume, an overlap for
   a static volume, and simulation contacts only when a physical response is wanted. `.Touched` is
   neither reliable nor secure as a hit detector.
4. **Apply motion at assembly level.** Forces on any part act on the whole assembly. Use
   `LinearVelocity`, `AngularVelocity`, `VectorForce`, `AlignPosition` and `AlignOrientation`;
   migrate BodyMovers when you touch that system.
5. **Set ownership deliberately.** Server-own gameplay-critical loose assemblies when needed;
   client ownership improves response but never authorizes results.
6. **Bound cost and lifetime.** Reuse query params, cap query frequency and result counts, and
   destroy temporary constraints, attachments and connections together.
7. **Check from code.** With the Studio MCP server connected, start play and use `execute_luau` on
   the `Server` datamodel to print the facts the change depends on: `AssemblyRootPart`,
   `AssemblyMass`, `GetNetworkOwner()`, `workspace:CollisionGroupsAreCollidable(a, b)`, and the
   result of one test query; then read `get_console_output`. If runtime access is missing, specify
   which checks still need Studio. Fast movers, ownership hand-off and two-client interaction
   need a Server & Clients run.

### When lots of parts slow down a phone

Compare the same scene at rest and in motion with the MicroProfiler. On a test copy, disable
one group of movers and compare physics, rendering and script time. Count active assemblies
as well as visible parts. Weld pieces that always move together, anchor static sets, and use
local visual effects for decorative motion. Preserve collisions and server authority where
gameplay depends on them. Repeat on target hardware and check interaction with two clients.

## Pattern: filtered server raycast

```lua
local Workspace = game:GetService("Workspace")

local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = {shooterCharacter}
params.IgnoreWater = true
params.CollisionGroup = "WeaponQuery"

local direction = aimDirection.Unit * MAX_RANGE   -- direction length is the range
local result = Workspace:Raycast(muzzlePosition, direction, params)
if result then
    local model = result.Instance:FindFirstAncestorOfClass("Model")
    local humanoid = model and model:FindFirstChildOfClass("Humanoid")
    if humanoid and serverCanDamage(shooter, model, result.Position) then
        humanoid:TakeDamage(serverWeaponDamage(shooter))
    end
end
```

`muzzlePosition` and `aimDirection` must come from server-known character and weapon state. A
raycast from a client-supplied origin is not validation (see `roblox-networking`).

## Pattern: overlap volume with explicit policy

```lua
local params = OverlapParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = {sourceCharacter}
params.CollisionGroup = "DamageQuery"
params.MaxParts = 64

local seen: {[Model]: boolean} = {}
for _, part in Workspace:GetPartBoundsInBox(hitboxCFrame, hitboxSize, params) do
    local model = part:FindFirstAncestorOfClass("Model")
    if model and not seen[model] then
        seen[model] = true
        validateAndApplyHit(model)
    end
end
```

Bounds queries test bounding boxes and return several parts per target, so deduplicate by model.
`WorldRoot:GetPartsInPart()` is exact but costs more. `OverlapParams.RespectCanCollide` switches
the query from `CanQuery` to `CanCollide`; set it on purpose or it silently overrides the flag
policy.

## Assemblies, force, and ownership

- Welded parts form one rigid assembly; force, impulse, velocity, mass and ownership act on the
  assembly. One anchored part anchors the whole assembly.
- Tune forces and impulses from intended acceleration times `AssemblyMass`, not by trial values.
- Automatic ownership moves nearby unanchored assemblies to clients. Call `SetNetworkOwner(nil)`
  for critical objects, then measure the server cost and responsiveness. Re-check ownership after
  anchoring changes; it is not always kept.
- A client owner can fake physical results and `.Touched` events. The server validates
  consequential hits, positions, timing and permissions independently.
- If `Workspace.AuthorityMode` is `Server`, the server owns simulation and clients predict nearby
  assemblies with rollback. Drive predicted forces and constraints from
  `RunService:BindToSimulation()` on both sides, not from `Heartbeat` or client-only scripts, and
  expect custom physics scripts to need changes when a place switches modes.

## Gotchas

| Symptom | Likely cause | Remedy |
|---|---|---|
| welded mechanism will not move | one part anchored | inspect the whole assembly; anchor only world roots |
| force too strong or too weak | assembly mass ignored | read `AssemblyMass`; size force for the intended acceleration |
| fast projectile misses | discrete contact sampling | swept query (`Blockcast`, `Spherecast`, `Shapecast`) per step; see `physics-tuning` |
| ray hits the shooter or effects | no filter or query group | reuse explicit params and a query collision group |
| one target damaged many times | overlap returned several body parts | deduplicate by model; attack ID or cooldown |
| exploit fires impossible touches | client owns the relevant part | server query plus context validation; deliberate ownership |
| invisible trigger blocks players or queries miss it | the three Can* flags conflated | set `CanCollide`, `CanTouch`, `CanQuery` independently |
| attachments pile up | temporary constraint lifecycle missing | create and destroy constraint, attachments and connections together |
| collision group "does not exist" at startup | groups registered from several scripts | register in one script before assigning |

## Resources

- Read `references/queries-and-ownership.md` when designing collision groups, query filters, a
  vehicle or other ownership-sensitive object, or a BodyMover migration; it has the flag roles,
  query choice, ownership debugging, and the physics test matrix.

## Related skills

- `physics-tuning`: timestep, jitter, tunnelling, mass ratios, and feel.
- `roblox-characters`: Humanoid and custom movement across respawns.
- `roblox-networking`: authoritative validation of client-requested physical actions.
- `roblox-studio-workflow`: visualization, Output, and multi-client verification.

## Version notes

Last verified: 2026-11-30.

- Collision groups are registered on `Workspace` or a `WorldModel` (`WorldRoot` methods), as the
  Collisions guide does. The older `PhysicsService` methods (`CreateCollisionGroup`,
  `SetPartCollisionGroup`, `GetCollisionGroupId` and similar) are deprecated; its name-based
  `RegisterCollisionGroup()` family is not. A `WorldModel` keeps its own matrix unless
  `UseWorkspaceCollisionGroups` is on.
- BodyMovers (`BodyPosition`, `BodyVelocity`, `BodyGyro` and others) are deprecated in favour of
  the constraint-based movers.
- Server Authority reached full release in July 2026; see `roblox-networking` for its rules.
- To re-check an API: append `.md` to its Creator Hub URL, or start from
  `https://create.roblox.com/docs/llms.txt`.

Sources: `https://create.roblox.com/docs/physics/assemblies`,
`https://create.roblox.com/docs/physics/network-ownership`,
`https://create.roblox.com/docs/workspace/raycasting`,
`https://create.roblox.com/docs/workspace/collisions`,
`https://create.roblox.com/docs/projects/server-authority`,
`https://create.roblox.com/docs/reference/engine/deprecated`,
`https://create.roblox.com/docs/physics/mover-constraints`.


## Skill: `roblox-simulator-economy`
*Source: awesome-gamedev-agent-skills-main*

# Roblox simulator economy

Choose the economy's numbers with a pacing table before writing gameplay code, then implement them
so the server owns every amount. The bundled scripts are pure Luau and run outside Studio with
Lune (install it from `https://github.com/lune-org/lune/releases`; `lune --version` to check).

## Workflow

1. **Inspect.** Find where currency, upgrade, and rebirth values live now and which scripts change
   them. List every RemoteEvent that touches currency and what each one sends.
2. **Write the numbers as one config table**: base income; each upgrade's `baseCost`,
   `costGrowth`, effect, and `maxLevel`; rebirth `baseRequirement`, `requirementGrowth`,
   `multiplierPerRebirth`; offline `maxHours`, `efficiency`. Server and client both read it.
3. **Run the pacing calculator** from the skill directory (paths are relative to it):
   `lune run scripts/balance.luau --print-defaults > economy.json`, edit the file, then
   `lune run scripts/balance.luau economy.json`. Read the `wait` and `vs prev` columns and tune
   until they match the targets below. `--help` lists every field and its allowed range; a
   missing file, invalid JSON, or out-of-range field prints an error and exits 1.
4. **Implement on the server** with the patterns below; read
   [references/server-patterns.md](references/server-patterns.md) for the full handlers. Copy
   `scripts/economy_math.luau` unchanged into a ModuleScript so the maths you tested is the maths
   that runs.
5. **Verify.** Run `lune run scripts/test_economy_math.luau` (exits 1 on failure) after any change
   to the maths module, and re-run the calculator on the final config. In Studio, with the MCP
   server connected, start play and fire the purchase handlers from `execute_luau` on the `Server`
   datamodel with valid ids, unknown ids, `0/0`, `math.huge` and negative values, then read
   `get_console_output` and the wallet. Purchases from two players, rebirth, and leave-and-rejoin
   need Server & Clients. Compare balances before and after, or state which checks remain.

## Formulas

| Quantity | Formula | Notes |
|---|---|---|
| Price of the next level | `floor(baseCost * costGrowth ^ owned)` | 1.07-1.15 for upgrades bought many times; 1.5-3 for rare large ones |
| Cost from level a to b | `baseCost * g^a * (g^(b-a) - 1) / (g - 1)` | Players pay the floored per-level sum, slightly less |
| Buy max | walk real prices until the next exceeds the balance or `maxLevel` | Safer than the log formula with floored prices |
| Rebirth requirement k | `baseRequirement * requirementGrowth ^ k` | |
| Rebirth multiplier | `1 + k * multiplierPerRebirth` | Additive grows slowly; multiplicative (`q ^ k`) grows exponentially |
| Offline income | `floor(min(away, maxHours * 3600) * rate * efficiency)` | Away time of 0 or less (clock went back) pays 0 |

Read [references/formulas.md](references/formulas.md) when you need a derivation, want to solve
for a parameter instead of trying values, or must explain the calculator's output.

## Pacing targets (starting points, not rules)

- **Early upgrades take seconds.** In the default config the first 10 levels take 3-10 s each.
- **Each rebirth should take only a little longer than the last**, for example x1.2-x1.5. The
  calculator's `vs prev` column is that ratio. With an additive multiplier it approaches
  `requirementGrowth` over time, so `requirementGrowth = 3` gives x2.0 rising to x2.7 and rebirth 8
  takes 137 days at the default income. `requirementGrowth = 1.8` gives x1.2 rising to x1.6.
- **Offline earns less than online.** An efficiency of 0.25-0.5 and an 8-12 hour cap keep playing
  worth more than idling without zeroing out players who log off.

## Server-owned purchases

A RemoteEvent carries what the player wants ("buy upgrade `Income`"), never an amount or a price.
The server looks up the price, checks the balance, spends, and grants without yielding in between.

```lua
-- ServerScriptService/Economy.server.luau (excerpt; full version in references/server-patterns.md)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local EconomyMath = require(ReplicatedStorage.Shared.EconomyMath)
local Config = require(ReplicatedStorage.Shared.EconomyConfig)

ReplicatedStorage.Remotes.BuyUpgrade.OnServerEvent:Connect(function(player: Player, upgradeId: unknown)
	local session = sessions[player]
	if not session or type(upgradeId) ~= "string" then return end
	local upgrade = Config.upgrades[upgradeId]
	if not upgrade then return end -- unknown id
	local owned = session.levels[upgradeId] or 0
	if owned >= upgrade.maxLevel then return end
	local price = EconomyMath.levelCost(upgrade.baseCost, upgrade.costGrowth, owned)
	if EconomyMath.trySpend(session.wallet, { [upgrade.currency] = price }) then
		session.levels[upgradeId] = owned + 1
	end
end)
```

- `trySpend` checks every currency in a multi-currency cost before subtracting any, and rejects
  negative or non-finite costs.
- **Rebirth on the server**: compare the server's balance with the requirement, then reset wallet
  and levels and increment the count. Never accept "I rebirthed" or a balance from the client.
- Rate-limit each remote per player with a token bucket (`roblox-networking`).

## Save data and offline time

- **Repair on load; never error.** Use `sanitizeAmount` (non-numbers, NaN, infinity and negatives
  become 0; fractions are floored) and `sanitizeLevel` (also clamps to the current `maxLevel`).
  Drop unknown upgrade ids and return a list of what was repaired, so old versions and edited data
  load cleanly.
- **Never save NaN or infinity.** A division by zero that reaches the wallet should be caught by
  the same sanitizers before saving.
- **Offline time comes from the server clock only**: save `os.time()` on the server when the
  player leaves; on join, `away = os.time() - lastSeen`. A missing or future `lastSeen` counts as
  now, which pays nothing.
- **Precision:** Luau numbers are doubles, exact for integers up to `2^53` (about `9e15`). If
  balances can pass about `1e15`, store a mantissa/exponent pair or a base-10 logarithm instead.

## Big-number display

`EconomyMath.formatNumber(value, decimals?)` uses the suffixes K, M, B, T, Qa, Qi, Sx, Sp, Oc, No,
Dc, Ud, Dd, Td, Qad, Qid, Sxd, Spd, Ocd, Nod, Vg (`1e63`), then scientific notation.

- **The rollover bug:** `999950 / 1000 = 999.95`, which rounds to `"1000.0K"`. Round first; if the
  rounded value reaches 1000, move to the next suffix (`"1.0M"`). The tests cover this case.
- Format on the client for display only; never parse a formatted string back into a number.

## Paid random items (eggs, crates, spins)

Roblox's paid random items policy applies when a random item is bought with Robux, directly,
through in-game currency bought with Robux, or inside a paid pack. The current rules are
summarized under Version notes; re-read the policy pages before shipping. The implementation rule
does not change: build the odds panel and the roll from one list, and give every outcome in it
some value to the player (no "nothing" result).

Build the odds panel with `EconomyMath.oddsPercent(outcomes)` and roll on the server with
`EconomyMath.pickWeighted(outcomes, rng:NextNumber())` from the **same** list (after applying any
boost), so shown and actual odds cannot drift. Check `PolicyService:GetPolicyInfoForPlayerAsync()` before
the spend and apply a restricted-player treatment when `ArePaidRandomItemsRestricted` is true.

For live tuning of prices and rewards without a server restart, and for funnel and currency
analytics, Studio's built-in `rbx-configs-experimentation` and `rbx-instrument-analytics` skills
(through the Studio MCP `skill` tool) cover ConfigService and AnalyticsService; this skill supplies
the numbers.

## Gotchas

- **Rebirth 6 takes weeks** → `requirementGrowth` far above the multiplier's growth; read the
  `vs prev` column and lower `requirementGrowth` or switch to a multiplicative multiplier.
- **Prices outrun income after ~20 levels** → `costGrowth` of 1.5+ on an upgrade meant
  to be bought 50 times (level 50 costs about 637 million times level 0); use 1.07-1.15.
- **Late game breaks after a few rebirths** → multiplicative multiplier (`1.5 ^ k`) without a
  matching requirement curve; keep `requirementGrowth / q` near the ratio you want.
- **Players gain currency they did not earn** → a remote accepts an amount or price, or the check
  happens only on the client; send ids, price on the server.
- **Two purchases pass one balance check** → the handler yields between check and spend; spend
  before any `task.wait`, DataStore call, or other yield.
- **Buy max freezes the server** → uncapped loop or a price of 0; pass `maxLevel`, keep
  `baseCost >= 1` (`maxAffordable` errors instead of looping forever).
- **Offline pays days of income** → client timestamp, no cap, or a corrupted `lastSeen`; use the
  server clock, cap, and treat future times as now.
- **HUD shows "1000.0K"** → `math.floor(x * 10) / 10` before choosing the suffix; use
  `formatNumber`.
- **A save fails or loads as garbage** → NaN or infinity reached the wallet; sanitize before save
  and on load.
- **Odds panel wrong after a one-per-player pet is owned** → outcomes a player can no longer get
  must leave the shown and rolled list; rebuild both from the same filtered list.

## Resources

Script paths are relative to the skill directory.

- `scripts/balance.luau`: run it (`--help` first) whenever you choose or change economy numbers.
  Prints per-level price, total, income and wait; per-rebirth requirement, multiplier, wait and
  ratio; offline maximum.
- `scripts/economy_math.luau`: copy it unchanged into a ModuleScript; read it only to look up a
  function's arguments. Formulas, `trySpend`, sanitizers, odds and `formatNumber`.
- `scripts/test_economy_math.luau`: run it after any change to the maths module (exits 1 on
  failure).
- [references/formulas.md](references/formulas.md): read when you need a derivation or the
  rebirth wait-ratio formula.
- [references/server-patterns.md](references/server-patterns.md): read when you implement the
  handlers: config layout, income tick, buy max, rebirth, load repair with offline income, and
  paid random item rolls.

## Related skills

- `roblox-luau` — services, ModuleScripts, and the client/server split.
- `roblox-networking` — remote validation and token-bucket rate limits.
- `roblox-datastores` — loading and saving the session this skill repairs.
- `roblox-ui` — shop, upgrade, and odds panels.
- `roblox-studio-workflow` — Server & Clients playtests.

## Version notes

Last verified: 2026-11-30.

- Rechecked 2026-12-14 with Lune 0.11.2. All 13 tests passed and the default JSON
  round trip produced a balance table. Luau 0.750 compiled all three scripts. The worked
  example in `references/formulas.md` was produced with 0.11.0.
- Paid random items policy, as summarized from the Creator Hub page and the Community Standards:
  - Show every outcome and its actual odds as percentages summing to exactly 100% before purchase.
    Long decimals may be rounded to four or more decimal places below the first non-zero digit,
    with a note that the shown total may not equal 100%.
  - If the list does not fit, open it from a control labelled "Info" or "Details" that is visible
    before purchase; an "(i)" icon alone is not enough.
  - Luck boosts, pity systems and other probability modifiers count: explain their effect
    numerically before purchase and show the boosted odds while active.
  - When a player can get an outcome only once, update the remaining odds for that player.
  - Every outcome must give the buyer some benefit; no outcome may simply lose the payment.
  - A paid pack or single transaction that includes a random item is a paid random item as a whole.
  - `ArePaidRandomItemsRestricted`: give those players a listed treatment (free earnable path,
    fixed disclosed order, direct purchase at expected value, hide, block with a message, or move
    them away). `IsPaidItemTradingAllowed`: when false, those players must not trade paid outcomes.
  - Declare paid random items in the Content Maturity questionnaire. Studio's Player Emulator
    (Test menu) toggles `ArePaidRandomItemsRestricted` and `IsPaidItemTradingAllowed` for testing.

Sources: `https://create.roblox.com/docs/production/monetization/paid-random-items`,
`https://about.roblox.com/community-standards#roblox-economy-paid-random-items`,
`https://create.roblox.com/docs/reference/engine/classes/PolicyService`,
`https://create.roblox.com/docs/reference/engine/datatypes/Random`,
`https://create.roblox.com/docs/assistant/skills`,
`https://github.com/lune-org/lune/releases` (0.11.2, 2026-11-30).


## Skill: `roblox-studio-workflow`
*Source: awesome-gamedev-agent-skills-main*

# Roblox Studio workflow

Work as a collaborator inside an existing place, not as if it were a blank text repository. This
skill owns how changes are made and proven; the domain skills own what the code does.

## Workflow

1. **Establish the source of truth.** Decide whether Studio, Rojo files, Script Sync, a package,
   or a generated build owns each subtree (`*.project.json` mappings, `PackageLink` objects). Edit
   only the owner; a Studio edit to a Rojo-mapped script is overwritten by the next sync.
2. **Inventory before proposing structure.** Search scripts, modules, remotes, tags and
   Attributes for the feature's current owner (`rg` over the Rojo tree, or `script_grep` and
   `search_game_tree` over Studio MCP). Run once and record existing warnings, so new ones are
   yours.
3. **Plan the smallest compatible edit.** Name the Instances and execution locations you will
   change. Reuse existing remotes, components, cleanup utilities, tags, folders, and config
   patterns. State any ownership question you could not resolve.
4. **Create real, meaningful objects.** Authored UI, folders, attachments, constraints, remotes and
   configuration stay inspectable in Explorer. Scripts add behavior and genuinely dynamic
   repetition; they do not hide the whole feature in runtime construction.
5. **Respect execution and replication.** Authoritative logic in server containers, persistent
   client logic in `StarterPlayerScripts`, per-character logic in `StarterCharacterScripts`, UI
   templates in `StarterGui`, shared modules and remotes in `ReplicatedStorage`, secrets and
   server assets in server-only containers. Check each `Script`'s `RunContext`.
6. **Test the actual risk** with the smallest rung of the verification ladder that covers it.
7. **Clean the experiment.** Remove temporary parts, test remotes, Command Bar fixtures, debug UI,
   prints, disabled duplicate scripts, placeholder assets, and diagnostic tags or Attributes. Stop
   the session and confirm the edit-mode hierarchy is clean (`search_game_tree` or Explorer).
8. **Report evidence precisely.** Changed Instances and files; modes and client counts; cases run;
   observed Output; failures and fixes; and what was not run. Label each claim executed,
   statically checked, prepared but not run, or unverified. "Looks right" and static inspection are
   never "tested in Studio".

## When Studio MCP is connected

If tools such as `list_roblox_studios` and `execute_luau` are available, drive the same ladder
through them instead of asking the user to click: pick the place with `list_roblox_studios`,
inventory, edit with `multi_edit`, run with `start_stop_play` and `execute_luau`, and collect
evidence with `get_console_output` and `screen_capture` from both server and client. For live
debugging, unit tests, device capture and profiling, call Studio's built-in skills (`rbx-debug`,
`rbx-unit-test`, `rbx-device-simulator-lua`, `rbx-perf-profiling`) through the `skill` tool.
Read `references/studio-mcp.md` for the tool map, limits, and safety rules.

When the tools are absent, the manual Studio and Rojo path is the full default; nothing here
requires MCP. If the user wants it connected, Roblox's official `roblox-get-started` skill handles
installation and connection.

## Execution-location map

| Location | Typical role | Key constraint |
|---|---|---|
| `ServerScriptService` | authoritative Scripts and modules | not replicated to clients |
| `ServerStorage` | server-only assets and data | clients cannot access it |
| `ReplicatedStorage` | shared modules, assets, remotes | visible to clients; no secrets |
| `StarterPlayerScripts` | client systems across respawns | cloned into `PlayerScripts` |
| `StarterCharacterScripts` | per-character client behavior | recreated each character |
| `StarterGui` | authored UI templates | cloned into `PlayerGui`; lifecycle follows `ResetOnSpawn` |
| `Workspace` | replicated world and live characters | streaming and ownership change what clients see |

## Reuse before adding

Before creating a RemoteEvent, search by purpose and read both endpoints. Before adding a
"manager" module, find the current feature owner. Before adding folders or tags, read the existing
naming and lookup patterns. Duplicate systems that both run double-bind input, save twice, create
two UI clones, or apply gameplay twice.

Use a folder when hierarchy expresses ownership, a tag to find related objects anywhere,
and attributes for small designer-editable values on each object. For instance, a server
script can maintain this index of door requirements as designers edit attributes or
models enter and leave the world. A missing entry means access is denied.

```lua
local tags = game:GetService("CollectionService")
local watched: {[Instance]: RBXScriptConnection} = {}
local requiredLevel: {[Instance]: number} = {}

local function watch(door: Instance)
    if watched[door] or not door:IsA("Model") then return end
    local function refresh()
        local level = door:GetAttribute("AccessLevel")
        if type(level) == "number" and level >= 0 and level < math.huge then
            requiredLevel[door] = level
        else
            requiredLevel[door] = nil
        end
    end
    watched[door] = door:GetAttributeChangedSignal("AccessLevel"):Connect(refresh)
    refresh()
end

local function forget(door: Instance)
    local listener = watched[door]
    if listener then listener:Disconnect() end
    watched[door] = nil
    requiredLevel[door] = nil
end

tags:GetInstanceAddedSignal("Door"):Connect(watch)
tags:GetInstanceRemovedSignal("Door"):Connect(forget)
for _, door in tags:GetTagged("Door") do watch(door) end
```

Check the server's player level against `requiredLevel[door]` when opening the door.
Try a pre-tagged model, a late spawn, an invalid attribute, removal and re-tagging.
Each change should update the requirement once. If the system has a shorter lifetime
than the place, disconnect the two tag signals and forget the remaining doors on teardown.

## Verification ladder

1. **Static:** project JSON and models build (`rojo build default.project.json -o check.rbxlx`),
   links resolve, selene and luau-lsp pass where the project uses them.
2. **Single session:** right execution context and hierarchy, no new Output errors or warnings,
   happy path and cleanup.
3. **Lifecycle:** respawn, reset, rejoin, streaming, or character replacement as relevant.
4. **Server & Clients:** at least two clients for remotes, replication, ownership, player
   interaction, joins and leaves, and targeted state.
5. **Device and input:** representative device profiles, orientation, touch, controller.
6. **Stress and failure:** malformed input, spam, empty and full content, rapid transitions,
   simultaneous actions, disconnects.

Use the smallest rungs that cover the change, and never report a lower rung as a higher one.
Use an available Studio connection or a project test plugin with `StudioTestService`.
If a mode is unavailable, say which interaction still needs a check and how to reproduce it.

## Gotchas

| Symptom | Likely cause | Remedy |
|---|---|---|
| Studio edit disappears after sync | generated or Rojo-mapped subtree edited | change the source files and resync |
| feature runs twice | duplicate Script, remote or controller | inspect first; consolidate under the existing owner |
| client cannot reach a module or object | wrong storage location | move shared content deliberately; keep secrets server-only |
| authored screen unreadable in Explorer | everything created by one LocalScript | named Instance shell plus small behavior modules |
| test passes only in solo Test | replication or lifecycle untested | Server & Clients and the relevant simulators |
| "clean" Output hides client errors | only server Output read | read each client and the server |
| shipped place has DebugFolder or prints | cleanup skipped | keep a cleanup list; inspect the hierarchy after the session |
| `list_roblox_studios` is empty | Studio closed, no place open, or MCP setting off | ask the user to open a place and enable the server |
| MCP edit landed in the wrong place | several Studio windows open | pass the `studio_id` from `list_roblox_studios` |
| Attribute or tag behavior silently fails | schema or class not validated | validate at setup; warn with the full Instance path |

## Resources

- Read `references/studio-verification.md` before reporting Studio validation, or when choosing
  test modes, building a temporary harness, or documenting an automation gap.
- Read `references/studio-mcp.md` when Studio MCP tools are available or you plan to use them.

## Related skills

- `roblox-luau`: services, Instances, events, and the execution model.
- `roblox-ui`, `roblox-networking`, `roblox-characters`, `roblox-physics`, `roblox-datastores`:
  feature work that uses this inspection and verification discipline.

## Version notes

Last verified: 2026-11-30.

- Studio MCP tool names and the built-in `rbx-` skills change with Studio releases; the dated list
  is in `references/studio-mcp.md`.
- Server & Clients and `StudioTestService:ExecuteMultiplayerTestAsync()` both allow up to eight
  clients.
- The Device Simulator toolbar and its Network Simulator left Studio beta on 2026-10-16
  (Test → Device Simulator; the toolbar sits at the top of the viewport). Some Creator Hub pages
  still show an old beta banner.
- Rojo 7.7.1 is the current release.
- Roblox docs for agents: append `.md` to any Creator Hub URL; the index is
  `https://create.roblox.com/docs/llms.txt`.

Sources: `https://create.roblox.com/docs/studio/testing-modes`,
`https://create.roblox.com/docs/studio/mcp`,
`https://create.roblox.com/docs/assistant/skills`,
`https://create.roblox.com/docs/reference/engine/classes/StudioTestService`,
`https://create.roblox.com/docs/reference/engine/classes/TestService`,
`https://devforum.roblox.com/t/full-release-new-device-simulator-toolbar-and-network-simulator/4861695`,
`https://devforum.roblox.com/t/test-graphics-and-memory-on-lower-end-devices-with-the-performance-simulator/4979313`,
`https://github.com/Roblox/roblox-studio-agent-plugin`.


## Skill: `roblox-ui`
*Source: awesome-gamedev-agent-skills-main*

# Roblox UI

Build editable Roblox interfaces that keep the experience's visual language and work on every
supported device. Start here for Roblox Instances and APIs. Add `game-ui-ux` if you also need
to design a flow across screens.

## Workflow

1. **Inspect before designing.** Inventory existing `ScreenGui`s, UI modules, fonts, colors, icon
   family, spacing, corners, strokes, animation timing, naming, and any `StyleSheet`/`StyleLink`
   tokens. Look at two viewports through Studio `screen_capture` or use existing references.
   Match that visual language.
2. **Define ownership and lifecycle.** `StarterGui` is the authored template; Roblox clones it into
   each `PlayerGui`. Decide per `ScreenGui` whether it survives respawn (`ResetOnSpawn = false`) and
   never keep references to a destroyed clone.
3. **Author a readable hierarchy.** Named, editable Instances plus small behavior modules. A screen
   should make sense in Explorer; procedural creation is for data-driven repetition only.
4. **Build responsive structure.** `UDim2` scale for placement, bounded offsets for components,
   matching `AnchorPoint`s, layouts, padding, and size constraints. Design an explicit narrow
   arrangement instead of shrinking the desktop panel.
5. **Handle obstructions.** Keep interactive UI inside `CoreUISafeInsets` (the `ScreenInsets`
   default) and away from the touch movement and jump controls; allow for TV overscan.
6. **Wire state and input.** Render from a small view state. Use `Activated` for buttons, explicit
   selected states, and a reachable gamepad path. Bind screen actions only while the screen owns
   them.
7. **Polish with restraint.** Hover, pressed, selected, disabled. Animate state changes, honor
   `GuiService.ReducedMotionEnabled`, and cancel tweens and connections on close.
8. **Check before reporting.** Build-level: `rojo build <project>.project.json -o out.rbxlx` must
   succeed for Rojo projects. Live, with the Studio MCP server connected: start play, open the
   screen from `execute_luau` on the `Client` datamodel, print `GuiService.SelectedObject` and the
   `AbsoluteSize` of the root and scroll canvas, then `screen_capture`; Studio's built-in
   `rbx-device-simulator-lua` skill (through the `skill` tool) switches device presets for the
   viewport matrix in `references/responsive-layout.md`. With a connected editor, test
   clipping, overlap, controller focus and respawn. Without Studio access, run the available
   build and layout checks and identify any unverified cases.

## Production structure

```text
StarterGui
└── InventoryGui (ScreenGui; ResetOnSpawn = false)
    ├── Root (Frame)
    │   ├── Header
    │   ├── Content
    │   │   ├── CategoryList
    │   │   ├── ItemGrid (ScrollingFrame)
    │   │   └── DetailsPanel
    │   └── Footer
    └── InventoryController (LocalScript)
ReplicatedStorage
└── UI
    ├── Components
    └── Theme
```

Names describe roles, not colors or positions. Repeated cells are templates or components; the
shell stays visible in Explorer.

## Patterns

### Layout that survives content and viewport changes

```lua
-- Authored on ItemGrid (ScrollingFrame):
--   AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.fromOffset(0, 0)
-- Children: UIPadding + UIGridLayout
local grid = itemGrid.UIGridLayout
local projectBreakpoint = 700 -- where this composition stops being usable, not a device name

local function applyComposition()
    local narrow = root.AbsoluteSize.X < projectBreakpoint
    categoryList.UIListLayout.FillDirection = if narrow
        then Enum.FillDirection.Horizontal
        else Enum.FillDirection.Vertical
    categoryList.Size = if narrow then UDim2.new(1, 0, 0, 40) else UDim2.new(0, 148, 1, 0)
    itemGrid.Position = if narrow then UDim2.fromOffset(0, 52) else UDim2.fromOffset(164, 0)
    itemGrid.Size = if narrow then UDim2.new(1, 0, 1, -52) else UDim2.new(0.58, -164, 1, 0)
    detailsPanel.Visible = not narrow -- narrow screens open details as a separate state

    local width = itemGrid.AbsoluteSize.X
    local columns = if width < 520 then 2 elseif width < 820 then 3 else 4
    local gap = 12
    local usable = width - itemGrid.UIPadding.PaddingLeft.Offset
        - itemGrid.UIPadding.PaddingRight.Offset - gap * (columns - 1)
    grid.CellSize = UDim2.fromOffset(math.floor(usable / columns), 112)
    grid.CellPadding = UDim2.fromOffset(gap, gap)
end

root:GetPropertyChangedSignal("AbsoluteSize"):Connect(applyComposition)
applyComposition()
```

`UIListLayout` for one-dimensional flow (with flex for shared space), `UIGridLayout` for uniform
cells, `UITableLayout` only for real tables. `AutomaticSize` fits content; `AutomaticCanvasSize`
fits scroll content. Bound extremes with `UISizeConstraint`, `UIAspectRatioConstraint` or
`UITextSizeConstraint` rather than one global `UIScale`. In a styled project, a `StyleQuery` can
switch rules at a size breakpoint without a resize script.

### One activation path and explicit gamepad entry

```lua
local GuiService = game:GetService("GuiService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local function usesDirectionalFocus(): boolean
    local preferred = UserInputService.PreferredInput
    return preferred == Enum.PreferredInput.Gamepad
        or preferred == Enum.PreferredInput.MicroGamepad
end

local function focusFirstItem()
    task.spawn(function()
        RunService.PreRender:Wait() -- the target must be rendered and selectable
        if root.Visible and usesDirectionalFocus() then
            GuiService.SelectedObject = firstItemButton
        end
    end)
end

local function openInventory()
    root.Visible = true
    focusFirstItem()
end

local function closeInventory()
    GuiService.SelectedObject = nil
    root.Visible = false
end

-- Owned by the screen lifecycle; disconnect on teardown.
local inputConnection = UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function()
    if root.Visible and GuiService.SelectedObject == nil then focusFirstItem() end
end)

firstItemButton.Activated:Connect(function()
    selectItem(firstItemButton:GetAttribute("ItemId"))
end)
```

Choose input-dependent UI from `UserInputService.PreferredInput`, which follows the player's
primary device. `TouchEnabled` and `GamepadEnabled` are capabilities (a touch laptop reports
touch), and `GetLastInputType()` flips on every stray input. Set `NextSelection*` where automatic
navigation is ambiguous (grids, sidebars, modals). A modal traps focus with
`SelectionGroup = true` plus `SelectionBehavior*` set to `Stop`, and restores a sensible selection
on close. If the default selection adornment overwhelms the design, give it a project-owned
`SelectionImageObject`; do not remove focus feedback.

### State transition without animation noise

```lua
local TweenService = game:GetService("TweenService")
local GuiService = game:GetService("GuiService")
local fade = TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local activeTween: Tween? = nil

local function setPanelVisible(visible: boolean)
    if activeTween then activeTween:Cancel(); activeTween = nil end
    local target = if visible then 0 else 1
    panel.Visible = true -- panel is a CanvasGroup
    if GuiService.ReducedMotionEnabled then
        panel.GroupTransparency = target
        panel.Visible = visible
        return
    end
    local tween = TweenService:Create(panel, fade, { GroupTransparency = target })
    activeTween = tween
    tween.Completed:Once(function(state)
        if state == Enum.PlaybackState.Completed and not visible then panel.Visible = false end
    end)
    tween:Play()
end
```

Animate the panel once, not every descendant, and cancel the previous tween so a fast open and
close cannot leave the panel invisible but interactive.

In a styled project, a state change driven by a tag or `GuiState` can use a `StyleRule` transition
instead of a tween; transitions fire only for changes made through the styling system.

## Visual quality gates

- Build hierarchy with size, weight, contrast, grouping and whitespace before decoration. Use a
  small spacing scale and align to it.
- Keep the game's fonts, palette, icons, radii and strokes. In a styled project, change tokens and
  `StyleRule`s, not per-instance properties. With no system in place, define a compact token set
  (a token `StyleSheet` or module) instead of improvising per component.
- Corners where the form calls for them, not on every nested `Frame`. Avoid card-on-card shells,
  universal pills, arbitrary gradients, glows, neon outlines, heavy transparency or blur, oversized
  headings, meaningless icons, and huge empty panels.
- Buttons of different importance look different: primary, secondary, quiet, destructive, plus
  selected, pressed, hover and disabled states only as needed.
- Motion explains open and close, focus, confirmation, or spatial relationships. Keep it short and
  interruptible; no perpetual motion.
- On touch, keep bottom actions clear of the movement and jump controls, and show hints only for
  the current `PreferredInput`.

## Gotchas

| Symptom | Likely cause | Remedy |
|---|---|---|
| UI disappears or duplicates after respawn | wrong `ResetOnSpawn` policy or stale clone | choose the policy; reacquire from `PlayerGui`; clean old bindings |
| phone layout clips | desktop offsets or one global scale used as layout | narrow composition, layouts, bounds, Device Simulator checks |
| content under the topbar or notch | insets ignored or `ScreenInsets = None` | `CoreUISafeInsets` for interactive UI; bleed only decoration |
| scroll ends early | fixed `CanvasSize` | `AutomaticCanvasSize` or the layout's `AbsoluteContentSize` |
| controller gets stuck or escapes a modal | no entry selection or bad neighbor graph | set `SelectedObject`; define edges; `SelectionGroup` with `Stop` |
| panel invisible but still blocks clicks | interrupted tween left `Visible = true` | cancel the previous tween; hide on `Completed` |
| UI looks generated | decoration substituted for hierarchy | remove effects; align, reduce nesting, fix density and roles |
| Explorer shows only one script | whole interface built at runtime | author the shell as named Instances |
| connection or tween count keeps rising | screen rebinds without cleanup | own connections per screen; disconnect and cancel on teardown |

## Resources

- Read `references/responsive-layout.md` when a screen must adapt across viewports or a layout
  defect appears: layout primitives, flex, insets, density, and the required viewport matrix.
- Read `references/input-navigation.md` when implementing gamepad or touch focus, modals,
  Input Action System bindings for screen actions, or motion preferences.
- Build `assets/inventory-quality-test.project.json` with Rojo when you need an editable Instance
  fixture for layout review: `rojo build assets/inventory-quality-test.project.json -o inventory-test.rbxlx`
  from the skill directory. It is a test baseline, not a style to ship.

## Related skills

- `game-ui-ux`: information hierarchy, screen flow, accessibility, and design rules.
- `input-systems`: gameplay action mapping and device switching.
- `roblox-networking`: server-authoritative requests started from UI.
- `roblox-studio-workflow`: Explorer-first editing and Studio verification.

## Version notes

Last verified: 2026-11-30.

- `StyleQuery` and enhanced styling reached full release in May 2026; styling transitions are also
  fully released.
- `Enum.PreferredInput` values: `KeyboardAndMouse`, `Gamepad`, `Touch`, `MicroGamepad` (a gamepad
  without a thumbstick, such as a TV remote).
- `GuiBase2d.SelectionGroup` and `SelectionBehaviorUp/Down/Left/Right` are the property-based way
  to contain navigation. `GuiService:AddSelectionParent()`, `AddSelectionTuple()` and
  `RemoveSelectionGroup()` are deprecated; do not use them in new work.
- Rojo 7.7.1 builds the bundled fixture.
- To re-check an API: append `.md` to its Creator Hub URL, or start from
  `https://create.roblox.com/docs/llms.txt`.

Sources: `https://create.roblox.com/docs/ui/on-screen-containers`,
`https://create.roblox.com/docs/ui/position-and-size`,
`https://create.roblox.com/docs/ui/size-modifiers`,
`https://create.roblox.com/docs/reference/engine/enums/PreferredInput`,
`https://create.roblox.com/docs/reference/engine/classes/GuiService`,
`https://create.roblox.com/docs/assistant/skills` (built-in Studio skills),
`https://devforum.roblox.com/t/full-release-stylequery-more-styling-features/4566519`,
`https://create.roblox.com/docs/reference/engine/deprecated`,
`https://create.roblox.com/docs/reference/engine/classes/ContextActionService`.
