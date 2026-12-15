# lockin

A study tracker that locks your laptop while you study. Games, WhatsApp, Discord and every website not on your list stay blocked until you've done your time. YouTube lectures still work, without the feed, Shorts or recommendations.

## Install / update (Arch + Hyprland)

```fish
tar xzf lockin.tar.gz; cd lockin; ./install.sh
fish_add_path ~/.local/bin        # only if `lockin` isn't found
```

`install.sh` keeps your existing `~/.config/lockin/config.toml`, so your own edits survive updates.

Dashboard: **http://127.0.0.1:7777**. Bookmark it. Settings are at **http://127.0.0.1:7777/settings**.

**Extension:** after updating, reload it. In Chromium/Brave, open `chrome://extensions` and press the reload icon on lockin. On a first install, turn on Developer mode, click **Load unpacked** and pick `~/.local/share/lockin/extension`. Firefox and Zen need it signed with `web-ext sign --channel=unlisted`.

## Install / update (Windows 10 and 11)

1. Install Python 3.11 or newer from python.org: `winget install Python.Python.3.13`. The Microsoft Store version won't work.
2. Unzip lockin, open the `windows` folder and double-click **`install.cmd`**. Run it again to update.

It copies lockin to `%LOCALAPPDATA%\lockin`, adds a `lockin` command (open a new terminal first), and creates a Task Scheduler task called **lockin**. The task starts lockin when you sign in, and checks every minute that it's still running. The config is `%APPDATA%\lockin\config.toml`. Windows-style rules:

- **Apps** are program names from Task Manager's Details tab, with or without `.exe`: `steam`, `discord.exe`.
- **Windows** can also be folders: `*/steamapps/common/*` closes every Steam game, `*/epic games/*` every Epic game.
- Explorer, the taskbar, the Start menu, terminals and Python are never closed, whatever the config says.
- Keyboard shortcuts work anywhere in Windows (Ctrl+Alt+L / B / S by default, turned on in Settings). Waybar is Linux-only.
- To make the password stick, run `lockin passwd`, then `lockin harden` in a terminal opened with Run as administrator.

Load the extension in Chrome, Edge or Brave from `%LOCALAPPDATA%\lockin\app\extension` (Developer mode, Load unpacked). `windows\uninstall.cmd` removes lockin but keeps your history. It won't run while a session is running.

## The three ways to study

| | What it does | Can I stop? |
|---|---|---|
| **Timer** | Counts down. At zero it notifies you and **keeps counting up, still locked**. | Only after zero. |
| **Count up** | Counts up from 0, locked the whole time. Set a minimum before you start, or raise it while it runs. | Any time once the minimum is done (0 = no minimum). |
| **Pomodoro** | A focus block (say 50 min). At the end you get "Study time has ended" and the clock keeps counting. **You** start the break and pick its length and the next block's length. When the break ends, the next block **starts by itself** and everything locks again. | "Finish for now" once a block's time is done. |

Before the minimum, stopping, starting a break early, or **lowering** the minimum needs the password (or the phrase "i am choosing to quit" if no password is set). Raising it or adding time is always free. During a break, apps unlock. Ending the whole session during a break still needs the password.

Time the laptop spends asleep, or switched off, doesn't count toward the minimum or your stats.

## Subjects, goal and reports

The dashboard opens on today's total and your list of subjects, each with its time today. Pick timer, count up or pomodoro above the list, then press **Start** next to a subject. While you study, that subject's time and the day's total tick up, and the other subjects say **Switch**: switching moves the clock to another subject without ending the session.

**Edit subjects** below the list lets you rename, recolour, reorder and delete them. Renaming keeps a subject's time. Deleting only takes it off the list: its time stays in your totals, reports and CSV exports, and adding a subject with the same name brings it back with its time.

Your **daily goal** shows under today's total. Further down are your streak (days in a row at your goal, or 20+ min without one), time per subject, a 16-week grid, a **weekly report** you can page back through (total, change from the week before, best day, goal days, blocked attempts) and recent sessions. On Sunday at 8 pm you get the week's summary as a notification.

Download everything as CSV from the bottom of the dashboard, or with `lockin export sessions|subjects|days`.

Press `?` on the dashboard for keyboard shortcuts (Space to start your last subject, 1–9 then Enter to start another, S to stop, B for breaks).

## Settings

The Settings page edits the daily goal, pomodoro lengths, default profile, allowed sites, blocked apps and windows, YouTube rules per profile, scheduled sessions, Waybar and shortcuts. It's read-only while a session runs.

Changes are saved in `~/.config/lockin/settings.json`, which is merged over `config.toml`. `config.toml` itself is never rewritten, so your comments stay. Before each save the old files are copied to `~/.config/lockin/backups/`. "Undo all changes made on this page" deletes `settings.json` (after a backup).

The early-quit password can't be changed from the website. Use `lockin passwd` and `sudo lockin harden`.

## Start later

On the dashboard, press **Start later** above the subject list and say when: in so many minutes, or at a time (type either one and the other follows). Then press **Start at …** next to a subject. The page then counts down to the start. Nothing is locked while you wait. You can **Start now** or **Cancel** at any time without the password. When the time comes the session starts by itself, with a sound. If you're waiting more than 3 minutes you get a notification 1 minute before, and 5 minutes before if you're waiting more than 10.

From a terminal, add `--in` or `--at` to any session command:

```fish
lockin timer 50 --in 20 -s Physics     # 20 min from now
lockin pomo --at 15:30                 # at 15:30 (tomorrow if that's already passed)
lockin cancel
```

Only one session can wait at a time. Setting another replaces it, and starting a session by hand cancels it. If the laptop is asleep or off at that time, it still starts within 15 minutes of waking up. After that it's dropped and you get a notification.

## Scheduled sessions

Add them on the Settings page or as `[[schedule]]` in `config.toml`. lockin warns you 5 minutes before and then starts the session by itself. If a session is already running it skips it. If the laptop was off at that time, it still starts within 15 minutes of turning on.

## Waybar and shortcuts

Add this module to your Waybar config and put `"custom/lockin"` in a module list:

```json
"custom/lockin": {
  "exec": "~/.local/bin/lockin waybar --follow",
  "return-type": "json",
  "on-click": "xdg-open http://127.0.0.1:7777",
  "on-click-right": "~/.local/bin/lockin quick"
}
```

Classes for styling: `focus`, `over`, `break`, `planned` (set to start later), `idle`, `offline`. Turning Waybar off in Settings hides the module without editing Waybar.

Turn on **keyboard shortcuts** in Settings and lockin adds them with `hyprctl` while it runs (your `hyprland.conf` isn't changed). Defaults: `SUPER ALT L` start a session like your last one, `SUPER ALT B` break or back to work, `SUPER ALT S` next subject. Pick keys you don't already use.

## Commands

```fish
lockin timer 50 -s Physics
lockin countup --min 1h -s Maths
lockin pomo --focus 50 --break 10 -s Chemistry
lockin timer 50 --in 20                # start later (--at 15:30 works too)
lockin cancel                          # cancel it before it starts
lockin quick                           # same as your last session
lockin break --break 10 --next 50      # when a block's time is up
lockin break-or-resume | lockin skip-break
lockin subject Maths | lockin next-subject
lockin extend 15 | lockin min 90
lockin stop | lockin status | lockin stats
lockin report --weeks-ago 1
lockin export days > days.csv
lockin passwd                          # someone else types it
sudo lockin harden
```

`-p strict` / `-p deep` picks a blocking profile (see `config.toml`).

## How hard is it to cheat?

- **Kill the daemon:** systemd restarts it and the session resumes, even across a reboot. Time it was down doesn't count.
- **Edit the config or Settings:** ignored until the next session (that includes `max_session_hours`). Settings are read-only during a session.
- **Suspend the laptop or change the clock:** doesn't move you closer to the minimum.
- **Delete or edit the session file:** there are two sealed copies. If one is touched, the other is used. If both are, the session is rebuilt from your history and the current block restarts from zero.
- **Disable the extension:** your browser windows close within about 90 s.
- **Stop the daemon and use the browser:** the extension keeps blocking until the minimum would have been reached.
- **`systemctl --user disable lockin` + reboot:** this works. With sudo you can always get out, unless sudo itself needs the gatekeeper's password.
- **On Windows:** killing lockin in Task Manager gets it restarted within a minute. Disabling the **lockin** task in Task Scheduler works, the same way `systemctl disable` does on Linux. An administrator account can always get out.
