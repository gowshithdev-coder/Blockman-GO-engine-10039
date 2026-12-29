# JailBreak and GCube integration

The client toolbar's diamond wallet display is labeled **GCube**. It reads `Wallet::getDiamonds()`, so the number updates from the existing server wallet packet instead of being a client-only override.

The original JailBreak Lua source is under `engine-res-main/Script/g1001_g1030/JailBreak/src`; shared `base.*` Lua modules are under `engine-res-main/Script/Common`. The existing role-choice GUI in `Media/GUI/UI/JailBreakRoleChoice.json` is used by those scripts.

`ScriptMain.lua` enables `JailBreakLocalMode`. In that profile, role selection gets default level-one data in memory, and DB/Redis persistence and rank requests are skipped. Set the flag to `false` only when the server has the original DB/Redis services and game data endpoints configured.

## Start the Windows server

Run `tools/run-jailbreak-local.ps1` with the built `GameServer.exe` and a `res/client` folder containing `map/<MapName>` and the engine runtime resources. The map folder must be named by `-MapName`, and must contain the JailBreak map's complete YAML config set. The script checks the required files before starting.

```powershell
.\tools\run-jailbreak-local.ps1 `
  -ServerExe 'D:\path\to\GameServer.exe' `
  -MapRoot 'D:\path\to\res\client' `
  -MapName 'm101'
```

The Windows config parser now accepts `testgamedatadir` so this profile can locate the map folder. The Android APK bundles the JailBreak `g1014.1706090787451.zip` map, including its region files and YAML config set. On selection, the app stages the archive for the client map loader and extracts its region data into the local server world directory, replacing the old empty generated world on first use. The in-process server still uses its generic local rules; the archived JailBreak Lua is not yet wired into the standalone server, so roleplay mechanics remain limited.
