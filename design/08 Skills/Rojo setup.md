---
type: skill
status: learning
area: tooling
tags:
  - skill
  - rojo
created: 2026-12-21
updated: 2026-12-21
---
# Rojo setup
Part of [[Skills]] · Related: [[README|Vault setup]], [[Systems]], [[2026-12-21]]

<!-- status options: learning | comfortable | mastered -->

## What I'm learning
Rojo copies script files from this repo into Roblox Studio while you work. Claude writes and changes scripts as files in `src/`, Rojo pushes them into your open place, and you press Play to test. You keep building the map, parts and models in Studio exactly as you do now.

### What Rojo touches and what it doesn't
Rojo only manages three folders. Everything else in your place (Workspace, Lighting, your models, UI you build by hand) is yours and Rojo leaves it alone.

| Folder in the repo | Shows up in Studio as | Runs on |
| --- | --- | --- |
| `src/server/` | `ServerScriptService > Server` | The server |
| `src/client/` | `StarterPlayer > StarterPlayerScripts > Client` | Each player |
| `src/shared/` | `ReplicatedStorage > Shared` | Both (ModuleScripts) |

File names decide the script type: `Name.server.luau` is a Script, `Name.client.luau` is a LocalScript, `Name.luau` is a ModuleScript.

> [!warning] Edit scripts in VS Code, not Studio
> Inside those three folders, the files in the repo win. If you change a synced script in Studio, Rojo overwrites it the next time the file changes. Scripts you put anywhere else in Studio are safe.

## One-time install
You need three things: VS Code, the Rojo extension for VS Code, and the Rojo plugin for Studio.

1. **Get the repo on your PC.** If you already cloned it for Obsidian, use that same folder and pull the latest changes (GitHub Desktop: *Fetch origin*, then *Pull*).
2. **Install VS Code** from https://code.visualstudio.com.
3. **Open the repo in VS Code:** *File > Open Folder*, pick the repo folder (the one with `default.project.json` in it, not `design/`).
4. **Install the extensions.** VS Code asks *"Do you want to install the recommended extensions?"* Click **Install**. That adds:
   - **Rojo - Roblox Studio Sync** (runs Rojo for you)
   - **Luau Language Server** (autocomplete and error checking for Roblox scripts)

   If the prompt doesn't show, open the Extensions tab (Ctrl+Shift+X) and search for both by name.
5. **Install Rojo itself.** Click **Rojo** in the bottom status bar (or Ctrl+Shift+P, *Rojo: Open menu*). If Rojo isn't installed, the menu offers to install it: accept. The repo's `rokit.toml` pins the version (7.8.1) so we all run the same one.
6. **Install the Studio plugin.** In the same Rojo menu, choose **Install Roblox Studio plugin**. Restart Studio if it was open. You'll now see a **Rojo** button in Studio's **Plugins** tab.

## Every time you work
1. Open the repo in VS Code and pull the latest changes.
2. Click **Rojo** in the status bar, then click `default.project.json` to start the sync server. It shows a green tick when it's running.
3. Open your place in Studio. **Plugins > Rojo > Connect.** The address should be `localhost` port `34872` (the defaults).
4. Press **Play**. The Output window should show:
   ```
   [Server] Rojo sync OK
   [Client] Rojo sync OK
   ```
   Those two test scripts prove sync works. Claude will replace them once real systems exist.
5. When you're done, **Disconnect** in the Rojo plugin, stop the server in VS Code, and save or publish the place in Studio as usual. Rojo doesn't save your place for you.

## If something goes wrong
- **Connect fails in Studio:** the server isn't running. Repeat step 2 and check VS Code shows it as running.
- **Version mismatch warning:** the plugin and Rojo differ. Reinstall the plugin from the Rojo menu in VS Code.
- **A script I wrote in Studio vanished:** it was inside `Server`, `Client` or `Shared`. Put Studio-only scripts somewhere else, or ask Claude to move them into `src/`.

## Resources
- Rojo docs: https://rojo.space/docs/v7/
- VS Code extension: search *Rojo - Roblox Studio Sync* in the Extensions tab

## Practice tasks
- [ ] Install VS Code, the extensions and the Studio plugin
- [ ] Connect to a test place and see both "Rojo sync OK" lines in Output
