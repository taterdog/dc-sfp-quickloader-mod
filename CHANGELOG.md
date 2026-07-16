# Changelog

## v0.1.6-preview.1 - 2026-07-16

- Add a small pre-mod repair plugin for the known malformed generated
  `UnityEngine.CoreModule.dll` that can prevent MelonLoader's IL2CPP support
  module and gameplay mods from loading.
- Ship one ready-to-merge `Mods` + `Plugins` package for Windows Steam and for
  the Windows game running through Steam Proton on Linux or Steam Deck.
- Remove hardcoded development paths and use MelonLoader's platform-neutral
  game and user-data locations at runtime.
- Continue with the default `F` key, with a warning, if the configuration file
  is malformed or unavailable.
- Validate both shipped DLLs as revision-neutral, IL-only AnyCPU assemblies
  without native-library references.

## v0.1.5-preview.1 - 2026-07-15

- Fix quick loading for customer and DMZ switch panels built into the map.
- Keep loading within the focused customer or DMZ panel instead of crossing
  into an adjacent panel.
- Preserve purchased-switch targeting and avoid inactive panels.
- Add compact focus diagnostics when no switch or map panel can be resolved.
- Search for a target only after the quick-load key is pressed to reduce
  background performance impact.

## v0.1.4-preview.1 - 2026-07-15

Initial public preview.

- Bulk-load compatible modules from a held SFP/QSFP box with a configurable
  keyboard shortcut.
- Resolve purchased switches from their bodies or individual ports, including
  when the held box blocks the direct camera ray.
- Use Data Center's current standard-SFP and 40G/QSFP compatibility rules.
- Skip occupied and incompatible ports and update the held box after transfers.
- Add compatibility diagnostics for unsuccessful attempts.
- Reduce performance impact while holding a module box.
