# EMPRESS R.E.P.O. Dual Launcher (Linux)

A Tkinter GUI launcher that starts two R.E.P.O. instances on Linux using one Steam account for local multiplayer testing to be used with the R.E.P.O. Local Multiplayer Mod.

Both instances are forced to load BepInEx from your Gale profile (Keso or Gale mod manager).
No BepInEx installation is required inside the Steam game directory.

---

## Download (Recommended)

A precompiled binary is available from the **Releases** section.

This is the easiest way to use the launcher and does not require Python, PyInstaller, or build tools.

After downloading the binary, you must mark it as executable.

### Marking the binary as executable

Right click the file
Open **Properties**
Go to **Permissions**
Enable **Allow executing file as program**

You can then double click the file to run it.

Alternatively, you can use the terminal:

```bash
chmod +x repo-dual-launcher
./repo-dual-launcher
```

---

## What this does

* Launches two R.E.P.O. instances (Host and Client)
* Runs both instances in the same Proton prefix so the Local Multiplayer mod can share its lobby data between them
* Injects Doorstop and BepInEx from the Gale profile for both instances
* Prevents Unity from launching UnityCrashHandler instead of the game
* Does not require BepInEx inside the Steam game directory

---

## Requirements

* Linux
* Steam
* R.E.P.O. installed via Steam
* Proton installed (Proton 10, Proton Experimental, or similar)
* Gale Mod Manager or an existing Gale profile containing BepInEx
* The Local Multiplayer Mod by Zehs https://thunderstore.io/c/repo/p/Zehs/LocalMultiplayer/
* Python 3 with Tkinter (included on most distributions) - IF you are compiling from source only.

---

## BepInEx location

This launcher targets the Gale profile preloader DLL:

```
~/.local/share/com.kesomannen.gale/repo/profiles/Default/BepInEx/core/BepInEx.Preloader.dll
```

Mods and configs are loaded from:

```
~/.local/share/com.kesomannen.gale/repo/profiles/Default/BepInEx/plugins
~/.local/share/com.kesomannen.gale/repo/profiles/Default/BepInEx/config
```

If you use a different Gale profile, select the correct BepInEx.Preloader.dll for that profile.

---

## Usage

1. Launch the application
2. Confirm Steam root is detected or browse to it manually
3. Select a Proton version
4. Confirm the game executable is REPO.exe
5. Confirm the BepInEx DLL points to your Gale profile
6. Click EXECUTE LAUNCH
7. In the first window select Host
8. In the second window select Client

---

## Notes

* Steam Overlay may interfere with multi instance launching
* Windowed mode is recommended for testing
* Both instances share the same BepInEx profile and mods

---

## Folder expectations

### Steam root paths checked

* ~/.local/share/Steam
* ~/.steam/steam

### Game directory

```
$STEAM_ROOT/steamapps/common/REPO
```

### Proton directory

```
$STEAM_ROOT/steamapps/common/Proton*/proton
```

---

## Running from source

```bash
python3 launcher.py
```

---

## Building a standalone binary

### Arch, CachyOS, Manjaro

```bash
sudo pacman -S python-pipx
pipx ensurepath
pipx install pyinstaller

pyinstaller --onefile --noconsole --name repo-dual-launcher launcher.py
```

Output binary:

```
dist/repo-dual-launcher
```

### Ubuntu, Debian, Fedora

```bash
sudo apt install pipx
pipx ensurepath
pipx install pyinstaller
pyinstaller --onefile --noconsole --name repo-dual-launcher launcher.py
```

---

## License

MIT
