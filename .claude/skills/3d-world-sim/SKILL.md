---
name: 3d-world-sim
description: Patterns and pitfalls for growing this raylib-zig + zflecs scaffold from its 2D ball demo into a streamed 3D world, native and wasm32-emscripten alike. Use whenever the work touches a first-person camera, terrain chunks streamed round the player, procedurally placed props, LOD, fog, frustum culling, mouse/touch/gamepad look, walking and collision, an external terrain generator (e.g. a Rust crate), or browser buttons that drive the game, even if the user doesn't say "3D world".
---

# 3d-world-sim

Patterns that held up while growing this scaffold into a streamed 3D world
(reference: [dynnamitt/zig-fatmile](https://github.com/dynnamitt/zig-fatmile);
`zig-fatmile:` paths are in that repo, not this one). Each rule has its reason;
keep the reason when you adapt the rule. The repo's `CLAUDE.md` (toolchain, web
build, fixed clock, zflecs conventions) still applies and isn't repeated here,
except that once the world outgrows `sim`, the split below replaces its "keep
systems in `sim`" rule.

## 1. Module layering

Split `sim` by what each part imports, one directory per module with a root
file of the same name, wired with `addImport` in `build.zig`:

| module | imports | holds |
|---|---|---|
| `core` | nothing | math and data: vectors, frustum, noise, chunk reader, mesh vertex arrays, streaming plan, ground rule |
| `game` | `zflecs`, `core` | components, systems, `register(world, …)` |
| exe | `raylib`, `zflecs`, `core`, `game` | window, frame loop, input → intent, `render/` |

- **Never import raylib from `core` or `game`.** Make both test roots
  (turn `build.zig`'s single `sim_tests` into a loop over module roots), so
  everything that doesn't draw is tested with no window or GPU. Test systems
  by stepping a test world with a stub (e.g. a stub ground).
- **`render/` only reads** ECS data and `core` types, so the renderer can be
  swapped.
- One concern per file. A file that is one type is named after it
  (`Frustum.zig`, fields at top level via `@This()`); a file of functions is
  lower-case (`streaming.zig`). Tests at the bottom; each module root runs
  `testing.refAllDecls(@This())`.
- Colours are `0xRRGGBBAA` `u32`s in `core/palette.zig`; the ones the page
  needs are repeated in `web/shell.html`.

## 2. Web and native run the same code

No `if (emscripten)` in game, loading or rendering code. The only platform
differences are the frame-loop driver and the allocator shim (`pub const os`),
both in `main.zig`. If something can't work the same on both, change the approach.

- **Page buttons press the game's own keys**, so the game has no web-only
  input path. GLFW reads `keyCode`, which a synthetic event can't set, and a
  press shorter than a frame goes unseen (`web/shell.html`):

  ```js
  function sendKey(type, letter) {
    var e = new KeyboardEvent(type, { key: letter.toLowerCase(), code: "Key" + letter, bubbles: true });
    Object.defineProperty(e, "keyCode", { get: function () { return letter.charCodeAt(0); } });
    window.dispatchEvent(e);
  }
  function pressKey(letter) { sendKey("keydown", letter); setTimeout(function () { sendKey("keyup", letter); }, 60); }
  ```

- **State the page shows comes from an exported getter**
  (`export fn <app>_<state>() bool` in `main.zig`, listed as `_<app>_<state>`
  in `EXPORTED_FUNCTIONS` in `build.zig`; prefix it with the repo's own name),
  read each `requestAnimationFrame`. Natively nothing calls it.
- Stop `mousemove` over the page's buttons in a capture listener registered
  before GLFW's, or the in-game pointer chases the mouse onto them.
- Canvas: `touch-action: none`, fixed `100vw × 100vh`, `FLAG_WINDOW_RESIZABLE`
  on both platforms; draw with `rl.getScreenWidth/Height`, never the start size.

## 3. Frame loop and camera

- Draw the eye interpolated by `clock.alpha()` between the last two fixed
  steps, as the ball demo does for positions.
- Never change what a system reads (terrain, blockers) during a step: do
  terrain edits, loads and raycasts after the steps.
- Mouse look: `rl.disableCursor()` by default; a left click re-locks it (on
  web the browser frees it on Escape). Skip the mouse delta on the first frame
  and the one after a lock change.
- **A press never turns the view.** Emscripten's GLFW makes a touch a left
  press and jumps the mouse position to the finger. Turn the held pointer's
  position into motion only while the same pointer (mouse, or touch id) was
  held last frame (`zig-fatmile:src/core/Drag.zig`):

  ```zig
  pub const Pointer = union(enum) { mouse, touch: i32 };
  pub const Held = struct { by: Pointer, at: [2]f32 };
  held: ?Held = null,

  pub fn update(d: *Drag, now: ?Held) [2]f32 {
      const last = d.held;
      d.held = now;
      const n = now orelse return .{ 0, 0 };
      const l = last orelse return .{ 0, 0 };
      if (!std.meta.eql(l.by, n.by)) return .{ 0, 0 };
      return .{ n.at[0] - l.at[0], n.at[1] - l.at[1] };
  }
  ```

- A gamepad stick counts as "used" when it crosses its deadzone, not while it
  rests past it (a drifting stick would otherwise steal the aim).
- The far clip plane grows with the camera's height.

## 4. Runtime-generated world

- **Never check generated chunks in.** Keep one fixture chunk for tests, a
  test in the generator's crate that fails when it goes stale, and an
  `UPDATE_FIXTURE=1` switch that remakes it.
- A port of generator code (its grid layout, rounding) copies the original
  constant for constant and is tested against the real fixture. When the
  generator changes, remake the fixture and fix the port, never the tests.

### If the generator is in Rust: linking it (native + web)

The FFI crate is a C ABI shim with no logic. In `build.zig` (one function, e.g. `addRustLib`):

- `b.addSystemCommand(cargo build --release --lib --locked --target-dir=<crate>/target …)`
  with `has_side_effects = true` (cargo decides what is stale), then
  `addWriteFiles().addCopyFile` the `.a` into the zig cache for the link.
- Native: Rust's std needs an unwinder: `exe_mod.linkSystemLibrary("unwind", .{})`
  (Zig's bundled libunwind).
- Web: `--target wasm32-unknown-emscripten`, after raylib's existing
  "Activate EMSDK" step; `--config target.<triple>.linker='<emsdk>/upstream/emscripten/emcc'`;
  `-C link-arg=--no-entry` in `CARGO_TARGET_WASM32_UNKNOWN_EMSCRIPTEN_RUSTFLAGS`
  if a dependency is also a `cdylib`; add the `.a` to emcc's Run step with
  `-fwasm-exceptions` (Rust's emscripten std uses wasm EH, and the link must match).
  Needs `rustup target add wasm32-unknown-emscripten`.

## 5. Chunk streaming (`zig-fatmile:src/core/streaming.zig`)

- Two radii: chunks within `load` steps are wanted, loaded ones are freed past
  `keep > load`, so walking back and forth over a border doesn't reload.
- A load budget per frame, nearest first (spiral) — but at least
  `crossingLoads = 2 * load + 1`, the far side of a whole border crossing, so
  the range stays loaded while walking, not just once loading settles.
- State the guaranteed loaded radius as a constant, check it with a sampling
  test, and `comptime`/`std.debug.assert` that fog ends inside it
  (`fog_end <= min_loaded_radius`): the player never sees the world's edge.
- Load props a few chunks per frame after their chunk, nearest first.
- The plan is pure math in `core`; the exe only does the FFI and GPU work it
  is told to.

## 6. Rendering on raylib

- **Frustum culling** from rlgl's own matrices, so it matches what the GPU
  clips: `rlGetMatrixModelview().multiply(rlGetMatrixProjection())`, rows
  `{m0,m4,m8,m12}…`, Gribb–Hartmann planes, box test on each chunk's AABB
  (`zig-fatmile:src/core/Frustum.zig`, `zig-fatmile:src/render/terrain.zig: frustumOf`).
  Also skip boxes the fog wholly hides (`zig-fatmile:src/core/sky.zig: hiddenByFog`).
- **Shader headers by `rlGetVersion()`, not the build target** (GL 3.3, 2.1,
  ES 2.0, ES 3.0): one GLSL body using `IN`/`OUT`/`FRAG_COLOR` macros behind a
  per-API header (`zig-fatmile:src/render/glsl.zig`). ES 2.0 needs
  `GL_OES_standard_derivatives` for `fwidth`.
- Look uniform locations up once; pass positions relative to the eye
  (mediump precision on web).
- **Sky**: a full-screen quad at the far plane drawn *after* the terrain, so
  the depth test shades only uncovered pixels. Fog the terrain into the sky's
  horizon colour by distance.
- **Per-vertex data in the colour's alpha byte**: a flag (0x00/0xFF) or a
  prop's size. Then alpha never means transparency for that mesh.
- **LOD without popping**: a near and a far mesh per chunk, and each draw
  gets a `showRange`. The vertex shader measures distance from the *prop's
  centre* (carried in a spare attribute, e.g. texcoord) and throws every
  vertex of a prop outside the range out of the clip volume, so each prop
  draws whole at exactly one level (`zig-fatmile:src/render/props.zig`):

  ```glsl
  float d = length(vertexTexCoord - viewPos.xz);          // prop centre
  gl_Position = (d >= showRange.x && d < showRange.y) ? mvp * vec4(vertexPosition, 1.0) : vec4(2.0, 2.0, 2.0, 1.0);
  ```

  Optionally cut small props sooner: zig-fatmile packs each prop's size into
  vertex alpha and ends its range at `min(showRange.y, size * sizeCull)`.

  Build near meshes only while the eye is close, with hysteresis on that
  distance so a mesh isn't rebuilt and freed every frame at the edge.
- Particles (e.g. debris) are a closed formula of time from a seed, with no
  per-particle state; aged at fixed steps, drawn at the interpolated age.

## 7. Walking and collision

- Ground rule: can't climb a slope steeper than the limit, can always slide
  down.
- Blockers are vertical cylinders over a height span, grown by the body's
  radius. Push the attempted position out of each one the walker's
  feet-to-head span meets, along its normal, *before* the ground check — the
  walker slides round instead of stopping.
- Aim: raycast the ground up to a reach, then cut the ray at the first
  blocker it meets.
- Keep blockers per chunk; a chunk and its neighbours hold all that can reach
  a point.

## 8. Procedural placement

- **Every draw from a stream keyed by (seed, cell, stream)** alone, so a
  chunk built again — after unload, or after an edit — gets the same props
  (zig-fatmile keys on its hex cell's `q, r`; `zig-fatmile:src/core/Rng.zig`):

  ```zig
  inner: std.Random.DefaultPrng,

  pub fn init(seed: u32, cell: [2]i32, stream: u8) Rng {
      const key = [_]i32{ cell[0], cell[1], stream };
      return .{ .inner = .init(std.hash.Wyhash.hash(seed, std.mem.asBytes(&key))) };
  }
  ```

- The game's own seeds for its own noise (fBm), separate from the terrain
  generator's. Noise mapped to `0..1` between two levels sets how much of an
  area is covered; a scatter loop adds props until that cover is met or N
  tries in a row fail, with odds of clumping next to an existing prop.
- Place on the ground *as generated* (store each edited cell's original
  height), so a player edit only takes props away, never moves them.
- One function places a whole chunk in order (e.g. rocks → plants →
  any game-specific pass); callers use it, not the parts.

## 9. ECS layout for a world (`zig-fatmile:src/game/chunk.zig`)

- One entity per prop, each `ChildOf` one parent entity per chunk.
  Unloading deletes the parent, and flecs deletes the props with it.
- Read a chunk's props per table through a query
  `{ id(T) In, pair(ChildOf, parent) }`, appending `ecs.field(&it, T, 0)` whole.
  On an early return, `ecs.iter_fini(&it)`.
- Delete by predicate in two passes: collect the doomed entities, then
  delete (deleting while iterating moves rows under the iterator).
- Spawn and delete between steps, never inside one. Meshes are rebuilt from
  the entities, so the ECS is the single source of what stands where.

## 10. Process (optional)

- **Consider a GPU-cost log**, newest first: for every change to
  what the GPU draws (tris per prop/cell/LOD, density, draw distance, loaded
  range, draw calls per chunk), the tris per unit, the exact constant name and
  file, the count on the fixture chunk, and whether it was measured or
  estimated. Each named knob is a future runtime tunable.
- Sprites, if any: convert outside the build (e.g. SVG → PNG by script);
  commit the PNG, `@embedFile` it, draw at a whole-pixel scale.

## Common mistakes

| Mistake | Fix |
|---|---|
| `@import("raylib")` in `core`/`game` "just for `Vector3`" | own `Vec3` in `core`; convert in `render/` |
| `if (builtin.os.tag == .emscripten)` in game code | change the approach; only the loop driver and allocator differ |
| Shader `#version` chosen by build target | choose by `rlGetVersion()` |
| Mouse delta applied on the press frame | `Drag`: zero motion when the pointer changes or goes down |
| `load == keep` radius | `keep > load`, or border walks thrash loads |
| Fog end beyond the loaded radius | assert `fog_end <= min_loaded_radius` |
| Placement from one global RNG | key by (seed, cell, stream) |
| Deleting entities inside a query loop | collect, then delete |
