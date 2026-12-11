# Changelog

Notable changes to `deki-particles`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Changed
- Particles snap to whole pixels when the camera's *Pixel Snap* is on
  (deki-rendering moved Pixel Snap from each object to the camera).
- Code moved off C idioms, with no change in behaviour: `[[maybe_unused]]` in
  place of `(void)x`, `()` in place of `(void)` in parameter lists,
  `std::size` in place of `sizeof` division.

## 0.40.0

### Changed
- `minEngine` 0.40.0: built against engine 0.40.0. A build of this package
  from before does not load and is rebuilt.

## 0.30.0

### Changed
- `minEngine` 0.30.0: built against engine 0.30.0. A build of this package
  from before does not load and is rebuilt.

### Added
- Particles carry their sprite's filter (`QuadBlit::Source::filter`), so a GPU
  draws them as the image's Filter says.
- Particles carry their sprite's revision (`QuadBlit::Source::revision`), so a
  GPU drawing the 2D (`deki-gl`) uploads the sprite once, and the particle
  pass says it writes nothing into the frame buffer itself
  (`RenderPass::WritesBuffer`), so it costs nothing extra there.

## 0.22.0

### Changed
- A particle effect asset's inspector shows its node count and opens it in the
  Node Graph window; the section was empty.
- `minEngine` 0.22.0: built against engine 0.22.0. A build of this package
  from before does not load and is rebuilt.

## 0.21.0

### Added
- The particle pass says where it draws (deki-rendering's
  redraw-only-what-changed): each emitter's live particles, where they were
  and where they are (`ParticleEmitterComponent::ScreenBox`).

### Changed
- `minEngine` 0.21.0: built against engine 0.21.0. A build of this package
  from before does not load and is rebuilt.

## 0.20.0

### Changed
- `minEngine` 0.20.0: built against engine 0.20.0. A build of this package from before does not load and is rebuilt.
- Particles are drawn straight into the frame instead of through a composite, and in strips of rows or columns like everything else.
- The particle pass runs in a strip only for the objects with an emitter (`RenderPass::WantsObject`).

## 0.19.0

### Changed
- `minEngine` 0.19.0: built against engine 0.19.0, whose component metadata records the package each class is in. A build of this package from before does not load and is rebuilt.

### Added
- Japanese, Simplified Chinese and Korean: `editor/lang/ja.json`, `zh.json`
  and `ko.json` translate the names, tooltips and enum values this
  package's components show in the Inspector.
- The package's editor text goes through the editor's translation (`Tr`), so
  it shows in the editor's language. Needs the editor release that adds
  `Localization.h`; raise `minEngine` to it when releasing.

## 0.18.2

### Added
- `seed` on the Particle Emitter. 0 gives a different pattern each run, as before; any other value plays the same pattern every time, so renders of the effect can be compared.

### Fixed
- **Effects play on a device.** The effect asset's loader and the built-in
  modifiers registered themselves from static objects in files nothing else
  referenced, and a firmware links the game from an archive, so the linker
  dropped them: every emitter had no effect to play and drew nothing, with no
  error. They are registered by `DekiParticlesInitSystem()` now
  (`PACKAGE_HAS_SYSTEM_INIT`), as deki-fsm does.
- Particles are drawn the right way up. A particle that moved up in the world was drawn moving down, so a fountain sprayed toward the ground.

## 0.18.0

### Changed
- `minEngine` 0.18.0. Reflection ABI 21: the package must be rebuilt.
- **Names follow the code style** (deki-engine/docs/codestyle): types, functions and enum values are PascalCase, constants kPascalCase, members m_PascalCase, locals and parameters camelCase. The code is formatted with clang-format 22.
- The functions the editor finds by name are PascalCase: DekiParticlesRegisterComponents, DekiParticlesGetAutoComponentCount, DekiParticlesEnsureRegistered and the rest. Built against engine ABI 21; a build of this package from before does not load and is rebuilt.
- Renamed: `AssetTypeName` is `kAssetTypeName`; `StaticNodeDisplayName` and `StaticNodeDescription` are `kStaticNodeDisplayName` and `kStaticNodeDescription`.

### Removed
- The former names from before 0.16.0 (bare class names, and deki-gpio's
  `DekiEsp32::ESP32PinSetup`). A scene that old is upgraded with 0.17 first.

## 0.17.0

### Changed
- `minEngine` 0.17.0. Reflection ABI 20: the package must be rebuilt.
- The asset file is read into an External Deki::Buffer while it is parsed,
  not a std::vector on the internal heap.

### Fixed
- A particle graph asset loads on a device: its loader opened the path with
  `std::ifstream`, which cannot open `F:/` or `S:/`.

## 0.16.0

### Changed
- **Moved into the `DekiParticles` namespace.** Every component was declared at global
  scope, which made its identity a bare class name — the name a scene file
  stores and the name the registry keys on — so two packages defining one name
  collided there with nothing to tell them apart. Each component carries
  `DEKI_FORMER_NAME` with the name it was saved under before, so existing
  scenes load unchanged and are written back qualified on the next save.
  Code naming these types needs the namespace: `using namespace DekiParticles;` or a
  qualified name.
- Enum properties are stored by name rather than by number, so appending to an
  enum or reordering one no longer changes what a saved scene means. Files
  written before this still read.
- `minEngine` 0.16.0. Reflection ABI 17: the package must be rebuilt.

## 0.15.0

### Changed
- `ParticlePool`'s columns are `Deki::Buffer`, allocated through the engine
  with an explicit region instead of `new[]`.
- Blit sources are built from a named `PixelLayout`, and `Texture2D` comes
  from the engine core.

### Added
- This package declares its own memory region, which is what the open region
  names in engine 0.15.0 are for: a package can name a region the engine has
  never heard of, and a board's provider decides whether it has it.
