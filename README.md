# ZDirBackup
ZDirBackup is a **Discord-based automatic backup system** that lets you safely back up your bot’s working directory directly from Discord. It supports both **ZIP** and **RAR** formats, automatic scheduling, and simple or advanced setup modes—all through interactive Discord buttons and menus.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# 📦 ZDirBackup 

ZDirBackup is a **Discord-based automatic backup system** that lets you safely back up your bot’s working directory directly from Discord. It supports both **ZIP** and **RAR** formats, automatic scheduling, and simple or advanced setup modes—all through interactive Discord buttons and menus.

This guide explains how to **install, configure, and use** ZDirBackup as an end-user.

---

## 🧩 1. What You Need

Before using ZDirBackup, make sure you have:

* A **Discord bot** that you own and can DM.
* The following Python packages (they are installed automatically if missing):

  * `discord.py`
  * `rarfile`
* Optional: WinRAR installed (for RAR format support).

---

## ⚙️ 2. How to Access ZDirBackup

ZDirBackup can **only be used in Direct Messages (DMs)** with your bot.

### ▶️ Starting the Backup Interface

1. DM your bot the command:

   ```
   /zdirbackup OR !zdirbackup
   ```
2. If you are the **bot owner**, you’ll see an interactive backup control panel.
3. If you are **not the bot owner** or you try using it in a server, the bot will deny access and log the attempt.

---

## 🧭 3. Main Views

ZDirBackup offers **two modes**:

### 🔧 Advanced Mode (Default)

This mode gives you full control of your backup system: scheduling, paths, formats, and file filters.

### ⚙️ Simple Mode

For users who just want a quick setup with fewer settings. You can switch between modes anytime using the **“Switch”** button.

---

## 🧰 4. Buttons & Features Explained

Each button in the interface performs a specific action. Here’s what they do:

### ⏰ Set Schedule

* Opens a small input box where you can set how often backups should happen.
* You can enter time in various formats:

  * `10m` = every 10 minutes
  * `2h` = every 2 hours
  * `1d` = every day
  * `1w` = every week
* Once set, the bot confirms and shows the next scheduled time.

### 📦 Format Buttons (ZIP / RAR)

* Choose whether backups are compressed as ZIP or RAR.
* If RAR isn’t available, the RAR option will be disabled and backups will default to ZIP.

### 🗂️ Nested Folder (ON/OFF)

* **ON:** Backups are stored inside a timestamped folder (organized neatly).
* **OFF:** Files are saved directly in the root of the backup archive.

### 💾 Save Dumps (ON/OFF)

* Controls whether files in temporary or dump folders are included.

### 📦 Backup Backups (ON/OFF)

* **ON:** Includes previous backup files in new backups.
* **OFF:** Excludes the `data/zdirbackup` folder to prevent recursion.

### 📁 Include Paths

* Opens a window to specify which files or folders to include in backups.
* Enter one path per line (e.g.):

  ```
  src/
  data/config.json
  logs/
  ```
* Leave empty to include everything.

### 🚫 Exclude Paths

* Opens a window to specify files or folders to skip during backup.
* Enter one path per line (e.g.):

  ```
  __pycache__
  .git
  temp/
  ```

### 🗺️ Map Directory

* Scans your bot’s current working directory and sends you a list of visible folders and files.
* Useful to check what’s available for backup.

### ▶️ Enable / ⏸️ Disable Backups

* Turns the automated backup system **on** or **off**.
* You must set a schedule first before enabling automation.

### 🔄 Backup Now

* Instantly creates a backup and sends it to your DM.
* The bot will let you know the file size and where it was saved.

### ⚙️ Switch to Advanced / 🔧 Switch to Simple

* Switch between detailed (Advanced) and quick (Simple) setup views.

---

## 📁 5. Where Backups Are Saved

All backups are stored locally in the folder:

```
data/zdirbackup/backups/
```

Each backup file is named like this:

```
backup_YYYYMMDD_HHMMSS.zip
```

or

```
backup_YYYYMMDD_HHMMSS.rar
```

If a backup is small enough (<25 MB), the bot will also **send it to you via DM**.
If it’s too large, it will just tell you where the file was saved on disk.

---

## 🔄 6. Automated Backup System

Once enabled, ZDirBackup checks every 60 seconds if a backup is due.

* If it’s time, it automatically creates and saves a new backup.
* It also logs the result in:

  ```
  data/zdirbackup/backup_log.txt
  ```
* Any errors are written to:

  ```
  data/zdirbackup/error_log.txt
  ```

---

## 🔐 7. Security

* Only the **bot owner (set by `BOT_OWNER_ID` in environment variables)** can access the backup interface.
* All unauthorized access attempts are logged in:

  ```
  data/zdirbackup/logs_attempts.txt
  ```

---

## 🧹 8. Troubleshooting

| Problem                      | Cause                       | Solution                                      |
| ---------------------------- | --------------------------- | --------------------------------------------- |
| ❌ "You are not authorized"   | Command used by non-owner   | Only the bot owner can run `/zdirbackup`      |
| ❌ RAR (Not Installed)        | WinRAR not installed        | Use ZIP instead or install WinRAR and restart |
| ⚠️ "No files were backed up" | Filters exclude everything  | Check your include/exclude paths              |
| ⚠️ "Backup too large"        | File > 25 MB                | File saved locally instead of Discord DM      |
| ❌ Backup failed              | Permission or missing files | Check `error_log.txt` for details             |

---

## 🏁 9. Summary

ZDirBackup automates your bot’s directory backups using simple Discord controls. With:

* **Interactive buttons and embeds** for setup.
* **ZIP or RAR compression**.
* **Automatic scheduling**.
* **Custom file filters**.
* **Manual or automatic operation**.

Everything is controlled through your DMs — no coding required.

---

**Created by:** *TheHolyOneZ*
**Project:** ZDirBackup
**Version:** 1.0 (BETA)
**License:** section: can be Found at the beginning of the file, lines 1–85.
