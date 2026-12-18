# Waystone

Waystone keeps your **Path of Building (PoE 2)** builds in sync with the Discord agent, and collects the build changes the agent suggests to you. When the agent suggests a change, Waystone puts it in its Build inbox and writes it to the in-game Build Planner, so you can open it in Path of Exile 2.

**[Download the latest release](https://github.com/pnktdot/waystone/releases/latest)**: the `Waystone-<version>-windows-x64.zip` file.

Needs Windows 10 or 11 (64-bit) and Path of Building Community (PoE 2).

## Set up

1. Unzip the folder anywhere (for example `Documents\Waystone`) and start `waystone.exe`.
   Windows may say "Windows protected your PC" the first time, because the app is not signed: click **More info**, then **Run anyway**.
2. Make a token at <https://pickle.nhop.me/account> (sign in with Discord).
3. In Waystone, open **Settings**: paste the token, press **Check**, pick the server, check the Path of Building builds folder, and press **Save**.

Waystone syncs every 30 seconds while it is open, or at once with **Sync now** (Ctrl+R). Closing the window quits it.

## What it does

- **My builds**: a build you save in Path of Building (Ctrl+S) goes to the agent, and a build saved with `/poe2 save` in Discord lands in your Path of Building folder. The newer one wins.
- **Ask for help**: pick your main character, press **Ask for help**, and choose a request (stuck, gems, passives, defences, levels, gear, damage, bosses) or write your own. A card shows while the agent works; the answer arrives in the Build inbox in a minute or two. The usual limits of the bot count.
- **Build inbox**: the changes the agent suggests, with notes and pictures (click one to enlarge it).
  - A gold dot marks a change you have not opened; the menu shows how many.
  - **In game** marks the change that is in your Build Planner now.
  - Pin, archive, or delete a change (with Undo), copy it for Discord, or ask a follow-up about it.
  - A change is marked obsolete when your character moved past it.
  - ↑ ↓ move through the changes, Delete deletes one. Drag the line between the panes to resize them.
- **The game**: the newest change of a build is written to `Documents\My Games\Path of Exile 2\BuildPlanner\<build>-proposed.build`. **Send to game** writes another one there.
- **Optional** (Settings): import your characters with the Path of Exile login of your Path of Building, only when you press Sync now.

## What it reads

Only your Path of Building build files and settings. It never touches the game: no game memory, no log files, and it does not read the clipboard. Your token is stored encrypted for your Windows user.

To remove Waystone, delete its folder and `%APPDATA%\waystone`.

---

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Built with [Slint](https://slint.dev). Fonts: Inter, Cinzel, and JetBrains Mono, under the SIL Open Font License (in the zip's `licenses` folder).
