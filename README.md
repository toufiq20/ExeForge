<p align="center">
  <img src="icon.png" alt="ExeForge icon" width="128">
</p>

<h1 align="center">ExeForge</h1>

**Drop a source `.zip` in, get a Windows `.exe` out.**

## About

ExeForge is a desktop app for Windows that turns a zipped source project into an `.exe` without typing build commands. It detects whether the project is Node.js, Python or C/C++, runs the matching build tool, and shows every line of output in an amber terminal-style window.

It is built with Electron.

![ExeForge Terminal tab, ready for a zip file](terminal.png)

### Features

- **Auto-detection** of Node.js, Python and C/C++ projects, with a manual override
- **Drag and drop** anywhere in the window
- **Batch queue** to build several projects one after another
- **Live build log** that you can clear, copy or save
- **Project explorer** to browse and preview the files in your zip
- **Build history** with buttons to open the folder, run the app or read the log
- **Toolchain check** that shows which build tools are installed
- Custom output name, version, icon and output folder

## Requirements

ExeForge does not include compilers or runtimes. Install only what your projects need and make sure it is on your `PATH`.

| Project type | You need | How ExeForge builds it |
|---|---|---|
| Node.js | [Node.js](https://nodejs.org) | Runs `npm install`, then the `dist:win` or `dist` script. With neither script, it packages the app with `pkg` (Node 18, x64). |
| Python | [Python 3](https://python.org) | Installs `requirements.txt` if present, then builds a single file with PyInstaller (installed automatically). |
| C / C++ | [MinGW-w64](https://www.msys2.org) | Compiles with `gcc` or `g++` and links statically. |

An internet connection is needed when a build has to download packages.

### Toolchain check

Open **Settings** to see which tools ExeForge can find on your PC. A missing tool only matters if your project needs it.

![Toolchain check in the Settings tab](toolchain-check.png)

## How to use

1. **Zip your source code.** Put `package.json`, your `.py` files or your `.c`/`.cpp` files at the top of the zip, or inside a single folder. Leave out `node_modules` to keep it small.
2. **Drop the zip** onto the ExeForge window, or press `Ctrl+O` to browse.
3. **Check the settings:**

   | Setting | What it does |
   |---|---|
   | Project type | Detected automatically. Change it if it is wrong. |
   | Output name | Name of the finished `.exe`. |
   | Version | Node.js only. Written into `package.json`. |
   | Icon (.ico) | Optional. Ignored when a Node.js project has its own `dist` script. |
   | Output folder | Where the `.exe` is saved. `%USERPROFILE%` and `~` work. |
   | Hide console window | For Python and C/C++ GUI apps. |

4. **Click Build .exe** (or press `Ctrl+Enter`) and watch the log. Press `Esc` to cancel.
5. **Get your app.** When the build succeeds, use **Show in folder**, **Run it** or **Copy path**. The default output folder is `Documents\ExeForge\output`.

### Browsing your files

After you drop a zip, open the **Explorer** tab to see the project tree. Click a file to preview it.

![Explorer tab with project tree and preview panes](explorer.png)

### Building several projects

- Click **+ Queue** to add the current project, then add more.
- If you drop several zips at once, the first one opens in the form and the others go to the queue. Click **+ Queue** to include the first one too.
- Open **Batch Queue** and click **Build all**. This also rebuilds finished items, so click **clear finished** first if you don’t want that.

![Batch Queue tab](batch-queue.png)

### Keyboard shortcuts

| Key | Action |
|---|---|
| `1` – `5` | Switch tabs |
| `Ctrl+O` | Browse for a zip |
| `Ctrl+Enter` | Build |
| `Esc` | Cancel the build |
| `Ctrl+L` | Clear the log |
| `F12` | Developer tools |

## Project layout tips

- **Python:** name your entry file `main.py`, `app.py`, `index.py` or `__main__.py`. Only `requirements.txt` is used to install dependencies.
- **C/C++:** source files must be in the project root or in `src/`. `Makefile` and `CMakeLists.txt` are not run, and extra libraries are not linked.
- **Node.js:** if your project has a `dist` script, ExeForge looks for the new `.exe` in `dist`, `out`, `release` or `build`.

## Troubleshooting

| Problem | What to try |
|---|---|
| A tool “was not found” | Open **Settings → toolchain check**. Install the missing tool, add it to `PATH` and restart ExeForge. |
| “Cannot create symbolic link” | Turn on Windows Developer Mode, or run ExeForge as Administrator. |
| Build failed | Click **Open full log**. Logs are also in the app data folder (**Settings → open data folder**). |
| Extracted files are gone | Drop the zip again. Old extracted projects are removed after 24 hours. |

## Security note

Building a project can run code from that project and its dependencies, such as npm install scripts. **Only build source code you trust.**

## License

MIT
