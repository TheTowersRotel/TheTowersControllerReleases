# The Towers Controller: installers

This repository only holds the Windows installers for **The Towers Controller** desktop app.
The source code is kept private. No passwords, keys or database details are ever stored here.

## Setting up a new PC

You need: a Windows 10 or 11 PC with internet, and the shared database connection string (ask the manager; it is never written on this page).

### 1. Download the installer
Open **[the latest release](../../releases/latest)** and, under **Assets**, click
`TowersController-Setup-<version>.exe` (about 130 MB).

### 2. Install it
1. Open the downloaded file.
2. Windows may say **"Windows protected your PC"** because the app isn't signed yet.
   Click **More info**, then **Run anyway**.
3. Click through the installer. It installs for the current Windows user only and adds a
   **The Towers Controller** shortcut to the desktop and Start menu. No admin password needed.

### 3. Connect it to the shared database (once per PC)
1. Open **The Towers Controller**. The launcher checks for updates, then shows
   **Ready, opening in 3…**
2. Click **Settings** (bottom left) **before the countdown ends**.
   Missed it? Close the app and open it again.
3. Under **Database**, choose **Shared database**.
4. Paste the connection string the manager gave you. It contains the database password,
   with no square brackets around it.
5. Under **Settings password**, choose a password of at least 10 characters and type it twice.
   Keep it with the manager: it is needed to open Settings on this PC again.
6. Click **Save and restart checks**. The connection string is stored encrypted on this PC only.

> If you skip this step the PC uses its own separate practice database with made-up data,
> not the venue's real tables, bills and bookings.

### 4. Sign in
Click **Open controller** (or wait for the countdown) and sign in with your staff or manager account.

## Updates
Each time the app opens it checks this page. When a newer version is out, the launcher shows
**Update required**: click **Install update**, wait a minute, and the app restarts on the new
version. The controller won't open until the update is installed, so every PC stays on the same version.

## Problems
| What you see | What to do |
|---|---|
| **Couldn't check for updates** | Check the PC's internet, then click **Try again**. |
| **Something went wrong** when opening | Open **Settings** and paste the connection string again: it may have a typo or the brackets left in. |
| Sample tables or logins like `manager` / `staff` | The PC is on its own practice database: do step 3. |
| The installer was blocked | Use **More info → Run anyway** (step 2). |
| **Settings are locked** and nobody knows the password | Uninstall the app, delete the file `%APPDATA%\The Towers Controller\settings.json`, reinstall and do step 3 again. |
| **Too many wrong passwords** | Wait the time shown (1 minute for Settings, 5 minutes for a sign-in), then try again. |
| Need to remove it | Windows **Settings → Apps → Installed apps → The Towers Controller → Uninstall**. |
