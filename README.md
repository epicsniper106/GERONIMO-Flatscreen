# GERONIMO Flatscreen

Play GERONIMO with a mouse and keyboard on a Windows PC. No VR headset required.

**Choose one download.** Both editions include the same gameplay, controls and optional Debug mode. They differ only in how you install and launch the mod.

| Download | Best for | What's included |
| --- | --- | --- |
| **[Automatic installer](https://github.com/epicsniper106/GERONIMO-Flatscreen/releases/latest/download/GERONIMO-Flatscreen-Automatic.zip)** | Most players | UE4SS v4.0.0, installer, two desktop shortcuts and the mod |
| **[Manual install](https://github.com/epicsniper106/GERONIMO-Flatscreen/releases/latest/download/GERONIMO-Flatscreen-Manual.zip)** | Players who manage their own UE4SS installation | Lua scripts, activation marker, instructions and controls. Requires a separate UE4SS download. |

Requires the Steam version of GERONIMO on 64-bit Windows. Tested on game build **27457411**. Close the game before installing or updating. Use one of the two ZIPs above. GitHub's generated source archives only contain the release documentation.

## Automatic install

1. Download the **Automatic** ZIP. Right-click it and choose **Extract All**.
2. Keep Steam open and double-click **Install.cmd** in the extracted folder. It runs a PowerShell installer that looks for GERONIMO and installs the mod and loader in the game folder.
3. If asked for the game folder, right-click GERONIMO in your Steam Library and choose **Manage → Browse local files**. Paste the path from the address bar into the installer.
4. Wait for the **Installed** message. Launch **GERONIMO Desktop** from your desktop. Choose **Single Player** to enter the Team Room.

The second shortcut, **GERONIMO Debug**, starts a separate testing profile with randomized gear. Use it for solo testing. Both shortcuts supply their own launch options.

To update, run the new installer with GERONIMO closed. It backs up existing mod scripts and keeps existing UE4SS files. If you use a different loader that supplies `dwmapi.dll`, resolve the conflict first.

## Manual install

1. In Steam, right-click GERONIMO and choose **Manage → Browse local files**. Open `Geronimo\Binaries\Win64`. You should see `Geronimo-Win64-Shipping.exe`.
2. If UE4SS v4.0.0 is already working, skip to step 3. Otherwise download **UE4SS_v4.0.0.zip** from the [official UE4SS release](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/v4.0.0). Extract it and copy `dwmapi.dll` and the entire `ue4ss` folder into **Win64**, beside the game EXE. Don't overwrite another loader's DLL.
3. Extract the **Manual** ZIP. Copy the **GeronimoDesktop** folder into `Win64\ue4ss\Mods`. When updating, move the old GeronimoDesktop folder outside Mods first. Check for `Win64\ue4ss\Mods\GeronimoDesktop\Scripts\main.lua`.
4. In Steam, right-click GERONIMO and open **Properties → General → Launch Options**. Save your old options, then add this line once.

   ```text
   -nohmd -fullscreen -GeronimoDesktop
   ```

5. Click **Play** in Steam. Choose **Single Player** to enter the Team Room. See `README.txt` for optional Debug setup.

## Controls and returning to VR

Open **Esc → Settings → Desktop settings** to change keybinds, mouse sensitivity and weapon positioning. Both downloads include **Controls.txt**.

| Keys | Action |
| --- | --- |
| WASD · Mouse | Move and look |
| 1 · 2 · Z | Primary, secondary, holster |
| Right mouse · Left mouse | Aim, fire |
| R · Double-tap R · Hold R | Tactical reload, fast reload, check magazine |
| F · Tab | Interact with an object or use a screen |
| I | Inspect weapon |

To play in VR, restore your original Steam launch options and use Steam's Play button. UE4SS remains installed. To remove the mod, close the game and move `GeronimoDesktop` out of `Win64\ue4ss\Mods`.

An unofficial community mod by **SPIXY**. The automatic edition includes [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) and its license. [Release history and checksums](https://github.com/epicsniper106/GERONIMO-Flatscreen/releases).