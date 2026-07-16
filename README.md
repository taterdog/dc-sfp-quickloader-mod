# Data Center SFP Quick Load

Data Center SFP Quick Load is an unofficial MelonLoader mod for the Steam game
**Data Center**. It moves compatible SFP/QSFP modules from the box in your hand
into compatible empty ports on the switch you are looking at.

## Features

- Loads every compatible module it can from the held box with one key press.
- Supports purchased switches and the customer/DMZ switch panels built into the
  map.
- Supports aiming at a device body or one of its individual ports.
- Only fills ports on the focused customer or DMZ panel.
- Leaves occupied ports unchanged.
- Leaves incompatible or excess modules in the box.
- Keeps the game's normal `E` interaction available by using `F` by default.
- Lets you change the activation key in a small text configuration file.
- Includes a pre-mod repair for a known generated-assembly defect that can stop
  MelonLoader's IL2CPP support module and gameplay mods from loading.

## Requirements and tested environment

- The Steam version of **Data Center** (app `4170200`).
- MelonLoader `0.7.3` configured for the game's .NET 6 IL2CPP runtime.
- One successful MelonLoader launch so `MelonLoader/Il2CppAssemblies` exists.
- A keyboard; controller and mouse bindings are not currently supported.

One managed package supports Data Center on Windows Steam and the Windows game
running through Steam Proton on Linux or Steam Deck. There is no separate
native-Linux DLL. The same `Mods` and `Plugins` files are used on both hosts.

The preview was tested at runtime with Data Center build `24198836`, Unity
`6000.4.12f1`, MelonLoader `0.7.3 Open-Beta`, .NET `6.0.36`, and Proton `11.0`.
The package passed platform-portability checks, but a native Windows runtime
smoke test is still pending. Game updates can require an updated mod release.

This mod is not affiliated with Waseku, Data Center, Steam, or MelonLoader.

## Install

1. Fully quit Data Center.
2. Install MelonLoader for Data Center if it is not already installed, launch
   the game once, and quit again.
3. Download
   [`DataCenterSfpQuickLoad-v0.1.6-preview.1.zip`](releases/v0.1.6-preview.1/DataCenterSfpQuickLoad-v0.1.6-preview.1.zip).
4. In Steam, open **Data Center > Manage > Browse local files**.
5. Merge the ZIP's `Mods` and `Plugins` folders into the Data Center folder
   Steam opened. If either folder is missing, create it directly beside
   `Data Center.exe` and `MelonLoader`, with the exact capitalization shown:

   ```text
   Data Center/
     Data Center.exe
     MelonLoader/
     Mods/
       DataCenterSfpQuickLoad.dll
       DataCenterSfpQuickLoad.deps.json
     Plugins/
       DataCenterCoreModuleRepair.dll
       DataCenterCoreModuleRepair.deps.json
   ```

   Do not put either folder inside `MelonLoader`. On Linux, use the game folder
   opened by Steam rather than a `compatdata` directory.
6. Start Data Center. `MelonLoader/Latest.log` should list `Data Center
   CoreModule Repair` and `Data Center SFP Quick Load v0.1.6`, followed by the
   normal initialization messages.

The ZIP checksum is published beside it in
[`SHA256SUMS`](releases/v0.1.6-preview.1/SHA256SUMS), and hashes for all five
packaged files are in
[`CONTENTS_SHA256SUMS`](releases/v0.1.6-preview.1/CONTENTS_SHA256SUMS).

### Why the Plugins files are included

Some Data Center updates make MelonLoader regenerate an invalid
`UnityEngine.CoreModule.dll`. The small Data Center CoreModule Repair plugin
runs before mods load, repairs only that known generated-metadata defect,
validates the result, and preserves a content-addressed backup. It does not
bundle or replace any Unity or game assembly. The shared plugin is managed
.NET 6 code and is the same on Windows and Linux/Proton.

## Use

1. Pick up a non-empty box of 1G, 10G, 25G, or 40G modules.
2. Stand near the destination device and center your view on the purchased
   switch, built-in customer/DMZ panel body, or one of its SFP/QSFP ports.
3. Press `F` once, or the key configured in
   `UserData/DataCenterSfpQuickLoad.cfg`.

The mod fills compatible empty ports across the focused parent device, not only
the single aimed-at port. It loads as many modules as the device can accept.
There is no confirmation prompt, selective-port mode, or undo command.

### Compatibility behavior

- 1G, 10G, and 25G modules use the game's standard class-0 SFP ports.
- 40G/QSFP modules use class-1 QSFP ports.
- Occupied ports are skipped.
- Incompatible and excess modules remain in the held box.

These rules mirror the game's current in-game compatibility behavior.

## Configuration

The first launch creates this file relative to the Data Center installation:

```text
UserData/DataCenterSfpQuickLoad.cfg
```

Its default content is:

```text
ActivationKey=F
```

Set `ActivationKey` to a Unity Input System keyboard key name such as `G`, `V`,
`Space`, `Digit1`, or `LeftShift`, then restart the game. Invalid values fall
back to `F` and produce a warning in `MelonLoader/Latest.log`. Key conflicts are
not detected automatically. If the configuration file cannot be read or
created, the mod also logs a warning and continues with `F`.

## Upgrade

1. Fully quit Data Center.
2. Merge the new package's `Mods` and `Plugins` folders into the Data Center
   installation, replacing all four existing files.
3. Remove stale renamed or duplicate copies of either DLL.
4. Restart the game and verify both components in `MelonLoader/Latest.log`.

Your configuration file remains in `UserData` during an upgrade.

## Uninstall

Fully quit the game and remove these files from `Mods`:

```text
DataCenterSfpQuickLoad.dll
DataCenterSfpQuickLoad.deps.json
```

Remove these shared files from `Plugins` only if no other installed Data Center
mod uses the CoreModule repair plugin:

```text
DataCenterCoreModuleRepair.dll
DataCenterCoreModuleRepair.deps.json
```

Optionally remove `UserData/DataCenterSfpQuickLoad.cfg` to delete the saved key
setting, then restart the game.

## Troubleshooting

### The mod does not load

- Confirm the two Quick Load files are directly inside `Data Center/Mods` and
  the two CoreModule Repair files are directly inside `Data Center/Plugins`.
- If `Mods` or `Plugins` is missing, fully quit the game and create it directly
  inside the Data Center installation folder. Do not create either folder
  inside `MelonLoader` or leave the files inside the downloaded ZIP.
- Confirm MelonLoader itself starts and uses its .NET 6 runtime.
- Remove duplicate or renamed copies of either DLL.
- If the log ends with `No Support Module Loaded!`, confirm the repair files are
  in the top-level `Plugins` folder, confirm the game folder is writable, and
  restart the game.
- Search `Data Center/MelonLoader/Latest.log` for both `Data Center CoreModule
  Repair` and `Data Center SFP Quick Load`.

### Pressing the key does nothing

- Confirm you are holding a non-empty SFP/QSFP module box.
- Aim near the center of a switch body or one of its ports and stand within
  roughly six metres.
- Confirm the configured key and restart after changing it.

If the mod cannot identify the focused device, it writes a `Quick-load focus
diagnostics` line to `MelonLoader/Latest.log` with targeting details.

### No compatible open ports are found

The target may be full or may expose the wrong port class for the held modules.
The mod writes a `Quick-load diagnostics` line to `MelonLoader/Latest.log` with
the detected module types, ports, and compatibility counts.

When reporting a problem, include that diagnostic line, the mod version, the
Data Center build, and the MelonLoader version. Do not post the entire log until
you have checked it for unrelated personal information.

## Changelog and support

See [CHANGELOG.md](CHANGELOG.md) for release notes. Use the repository's GitHub
Issues page for reproducible problems and include the diagnostic details listed
above.
