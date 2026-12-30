# CQ Toolkit for MicroStation

Linked Excel tables and Word documents for MicroStation, made for Caltrans District 7 (Civil and Electrical Department).

## Download

**[Download CQToolkitSetup.exe](https://github.com/Dichill/cq-toolkit/releases/latest/download/CQToolkitSetup.exe)**

Run it and click **Install**. No administrator rights are needed.

CQ Toolkit works fully offline: neither the add-in nor the setup connects to the internet (since version 1.0.6).
To update, download the newer `CQToolkitSetup.exe` from this page, close MicroStation, and run it.

Release notes for every version are on the [Releases](https://github.com/Dichill/cq-toolkit/releases) page.

## Manual installation (if the setup fails)

These steps put the files exactly where the setup does, so a later `CQToolkitSetup.exe` can update or remove them.
No administrator rights are needed. In the steps below, replace `<you>` with your Windows user name
(the folder name under `C:\Users\`) and `<version>` with the version you download, for example `1.0.5`.

### Before you start

- Close MicroStation.
- If MicroStation has never been started under your Windows account, start it once and close it, so its profile folder exists.

### 1. Download the package

1. Open the [latest release](https://github.com/Dichill/cq-toolkit/releases/latest) and download **`CQToolkit-<version>.zip`** (not the setup).
2. Right-click the zip → **Properties** → tick **Unblock** → **OK**.
   Without this, Windows blocks the downloaded DLL and MicroStation cannot load the toolkit.

### 2. Create the install folder

Press `Win + R`, type `%LOCALAPPDATA%` and press Enter. Inside it, create these folders:

```
CQToolkit\versions\<version>\
```

The full path is `C:\Users\<you>\AppData\Local\CQToolkit\versions\<version>\`.

### 3. Extract the zip into that folder

The folder must contain these items directly (no extra folder in between):

```
versions\<version>\
  Mdlapps\MicroStation.PlatformSdk.HostAddIn.dll
  Ribbon\CaltransBestRibbon.xml
  toolkit.cfg
```

If Windows created `versions\<version>\CQToolkit-<version>\…`, move its contents up one level.

### 4. Create `CQToolkit.cfg`

Open Notepad and paste the following, replacing `<you>` and `<version>`.
Use **forward slashes** and keep the trailing `/` on `CQTOOLKIT_ROOT`.

```
#----------------------------------------------------------------------
# CQ Toolkit - per-user configuration (managed by CQToolkitSetup.exe; do not edit)
#----------------------------------------------------------------------
CQTOOLKIT_VERSION     = <version>
CQTOOLKIT_ROOT        = C:/Users/<you>/AppData/Local/CQToolkit/versions/<version>/
%if exists (C:/Users/<you>/AppData/Local/CQToolkit/versions/<version>/toolkit.cfg)
%  include C:/Users/<you>/AppData/Local/CQToolkit/versions/<version>/toolkit.cfg
%endif
```

**File → Save As**, set *Save as type* to **All files (\*.\*)** and *Encoding* to **UTF-8**, and save it as:

```
C:\Users\<you>\AppData\Local\CQToolkit\CQToolkit.cfg
```

Make sure the name ends in `.cfg`, not `.cfg.txt` (in File Explorer: **View → Show → File name extensions**).

### 5. Link it from MicroStation

1. Open `%LOCALAPPDATA%\Bentley\MicroStation\`. For **each** version folder in it that has a `prefs\Personal.ucf` file:
2. Copy `Personal.ucf` to `Personal.ucf.cqbak` (backup).
3. Open `Personal.ucf` in Notepad, add this block at the very end (replace `<you>`), and save:

```
# >>> CQ Toolkit (added by Install-CaltransBestNative.ps1; remove with -Uninstall)
%if exists (C:/Users/<you>/AppData/Local/CQToolkit/CQToolkit.cfg)
%  include C:/Users/<you>/AppData/Local/CQToolkit/CQToolkit.cfg
%endif
# <<< CQ Toolkit
```

Keep the two marker lines exactly as written; the setup and the uninstaller look for them.

### 6. Check it

Start MicroStation and open a DGN file. The **CQ Toolkit** ribbon tab should appear.

If it does not, open **File → Settings → Configuration → Configuration Variables**:

| What you see | Fix |
|---|---|
| `CQTOOLKIT_ROOT` is missing | `Personal.ucf` does not include `CQToolkit.cfg`; check the path in step 5. |
| `CQTOOLKIT_ROOT` is set, but `MS_DGNAPPS` does not list `MicroStation.PlatformSdk.HostAddIn` | `toolkit.cfg` is not at the path in step 4. |
| Both are set, but there is no tab | The DLL is still blocked: unblock `Mdlapps\MicroStation.PlatformSdk.HostAddIn.dll` (Properties → Unblock) and restart MicroStation. |

### Updating by hand

Extract the new zip into `versions\<new version>\`, change the version in all four places in `CQToolkit.cfg`, and restart MicroStation.
`Personal.ucf` does not need to change. Running a newer `CQToolkitSetup.exe` also works with this layout.

### Removing by hand

Delete the CQ Toolkit block from each `Personal.ucf` (or restore the `.cqbak` backups), then delete `%LOCALAPPDATA%\CQToolkit`.
Your settings in `%APPDATA%\BEST For Caltrans` are kept.

---

This repository only hosts release downloads. CQ Toolkit is proprietary software; see [LICENSE.txt](LICENSE.txt).

Developed by Dichill T.
