# CQ Toolkit for MicroStation

Linked Excel tables and Word documents for MicroStation, made for Caltrans District 7 (Civil and Electrical Department).

## What is CQ Toolkit?

CQ Toolkit is an add-in for **MicroStation 2023** that places Excel ranges and Word documents into a DGN and keeps them
in sync with their source files. It replaces the BEST For Caltrans VBA macro with a faster, native tool.

- **Excel tables that look like Excel.** Column widths, row heights, merged cells, wrapping, borders, fills, colors and
  rotated text are reproduced from the workbook, drawn as ordinary MicroStation lines, fills and text grouped in one cell.
- **Word documents.** Paragraphs, lists and tables from a `.docx` are placed the same way.
- **Linked, not pasted.** Each placed table remembers its source file, sheet and range. When the workbook is saved
  (or the DGN is opened), changed tables are redrawn in place; unchanged ones are left alone.
- **Caltrans standards.** Optional: level `df_QTY-TABLE`, title in `BOLD` at 12 × 12, table text in `CTFONT1`,
  header row / sheet No. / TOTAL row at 8.75 with weight 2, and border weights that follow Excel (thin, medium, thick).
  Every value can be changed in **Settings → CAD Standards**.
- **Split tall tables** into side-by-side columns with the header rows repeated.
- **Pick ranges in Excel.** Select the range in a running Excel window instead of typing it.
- **Linked Content** lists every link in the DGN with its status, and lets you sync, relink or open the source.

Everything is in the **CQ Toolkit** ribbon tab: Table Importer, Sync Tables, Linked Content, Dimension Maps
(text sizes, row heights, column widths), Settings and About.

### How it works

1. The add-in reads `.xlsx` and `.docx` files directly (Excel and Word do not need to be open).
2. It computes the layout exactly as Excel or Word would show it, then draws it in MicroStation at your text scale.
3. The link (source path, sheet, range, a fingerprint of the content, and the placement settings) is stored on the
   placed element inside the DGN, so synchronization works for anyone who opens the file and can reach the source.

### Offline and private

- **No internet connections.** Since version 1.0.6, neither the add-in nor the setup contacts the internet:
  no update checks, telemetry, analytics, licensing or accounts.
- It only reads the files you link (local or on a network drive) and, when you use the range picker, talks to Excel
  on your own PC.
- It installs for your Windows user only: no administrator rights, nothing written to MicroStation's program folder.
- Files: the toolkit in `%LOCALAPPDATA%\CQToolkit`, settings in `%APPDATA%\BEST For Caltrans`, and one include line
  in each MicroStation `Personal.ucf`.

## Download

**[Download CQToolkitSetup.exe](https://github.com/Dichill/cq-toolkit/releases/latest/download/CQToolkitSetup.exe)**

Close MicroStation, run it, and click **Install**. No administrator rights are needed.

### Updating

CQ Toolkit does not update itself. When a new version is published, update it either way:

- **With the setup (recommended):** download the newest
  [CQToolkitSetup.exe](https://github.com/Dichill/cq-toolkit/releases/latest/download/CQToolkitSetup.exe),
  close MicroStation, run it, and click **Update**. Your settings are kept.
- **Manually:** download `CQToolkit-<version>.zip` from the [latest release](https://github.com/Dichill/cq-toolkit/releases/latest)
  and follow [Updating by hand](#updating-by-hand) below.

Release notes for every version are on the [Releases](https://github.com/Dichill/cq-toolkit/releases) page.
To remove CQ Toolkit, use **Windows Settings → Apps → CQ Toolkit for MicroStation → Uninstall**, or see
[Removing by hand](#removing-by-hand).

## Manual installation (if the setup fails)

These steps put the files exactly where the setup does, so a later `CQToolkitSetup.exe` can update or remove them.
No administrator rights are needed. In the steps below, replace `<you>` with your Windows user name
(the folder name under `C:\Users\`) and `<version>` with the version you download, for example `1.0.6`.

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
