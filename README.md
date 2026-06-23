# Mineflayer Minecraft Bot — Beginner-Friendly Edition

A ready-to-run Minecraft bot built with [Mineflayer](https://github.com/PrismarineJS/mineflayer). Designed so you only ever need to touch **one file** (`config/config.json`) to get it running — similar to how Aternos lets you manage a server without touching code.

## Features

- ✅ Auto-connects on startup
- ✅ Auto-reconnects after disconnects/crashes
- ✅ Clear, color-coded, timestamped console logs
- ✅ Anti-idle (random looking, jumping, small steps) so idle-kick plugins don't remove the bot
- ✅ Chat commands: `!ping`, `!status`, `!follow`, `!stop`, `!come`
- ✅ Robust error handling (won't crash on network errors or bad config)
- ✅ Clean folder structure, fully commented code
- ✅ Easy to extend with new commands

---

## Project Structure

```
mc-bot/
├── bot.js                  # Main entry point — connects bot, wires everything together
├── package.json            # Dependencies and start script
├── config/
│   └── config.json         # ⭐ The ONLY file most users need to edit
├── commands/
│   ├── index.js            # Auto-loads every command file in this folder
│   ├── ping.js              # !ping
│   ├── status.js            # !status
│   ├── follow.js             # !follow
│   ├── stop.js               # !stop
│   └── come.js               # !come
└── utils/
    ├── logger.js             # Console logging helper
    └── antiIdle.js            # Anti-idle movement logic
```

---

## File-by-File Explanation

### `config/config.json`
The only file you need to change to connect to your server:

```json
{
  "server_ip": "localhost",
  "port": 25565,
  "version": "1.20.4",
  "username": "MineBot",
  "cracked_mode": true
}
```

| Field | Meaning |
|---|---|
| `server_ip` | The server address (e.g. `play.myserver.com` or an Aternos IP). |
| `port` | The server's port. Default Minecraft port is `25565`. |
| `version` | The Minecraft version of the server, e.g. `"1.20.4"`. Must match the server. |
| `username` | The bot's in-game name. |
| `cracked_mode` | `true` = offline/non-premium auth (works on cracked/offline servers, including most Aternos servers). `false` = the server requires a real Microsoft/premium Minecraft account, and Mineflayer will prompt you to sign in with Microsoft the first time you run it. |

### `bot.js`
The main program. Loads the config, connects to the server, sets up auto-reconnect, anti-idle, and routes chat messages starting with `!` to the matching file in `/commands`. You generally don't need to edit this.

### `commands/index.js`
Automatically scans the `/commands` folder and loads every command file — so adding a new command never requires editing this file.

### `commands/*.js`
Each file is one chat command. They all follow the same shape:

```js
module.exports = {
  name: "mycommand",
  description: "What it does",
  execute(bot, username, args, state) {
    // your logic here
  },
};
```

- `bot` — the Mineflayer bot instance
- `username` — who sent the command
- `args` — any extra words after the command, e.g. `!follow Steve` → `args = ["Steve"]`
- `state` — shared bot state (e.g. `state.following`)

### `utils/logger.js`
Prints clean, timestamped, color-coded console messages (`info`, `success`, `warn`, `error`, `chat`).

### `utils/antiIdle.js`
Every 20–45 seconds (randomized), makes the bot look around, jump, or take a small step — enough to avoid most idle-kick plugins without looking obviously scripted.

---

## Adding Your Own Commands

1. Create a new file in `/commands`, e.g. `commands/heal.js`.
2. Use this template:

```js
module.exports = {
  name: "heal",
  description: "Example custom command.",
  execute(bot, username, args, state) {
    bot.chat(`Hi ${username}, this is a custom command!`);
  },
};
```

3. Save the file. Restart the bot. That's it — `!heal` now works in chat.

---

## Installation — Windows

1. **Install Node.js** (v18 or newer):
   - Download from https://nodejs.org (choose the "LTS" version).
   - Run the installer, accepting the defaults.
   - Verify it worked by opening **Command Prompt** and typing:
     ```
     node -v
     npm -v
     ```
     Both should print version numbers.

2. **Download/copy this project** to a folder, e.g. `C:\mc-bot`.

3. **Open Command Prompt in that folder**:
   - Open the folder in File Explorer.
   - Click the address bar, type `cmd`, press Enter.

4. **Install dependencies**:
   ```
   npm install
   ```

5. **Edit `config\config.json`** with Notepad to set your server's IP, port, version, and bot username.

6. **Start the bot**:
   ```
   npm start
   ```

You should see colored log messages in the console as the bot connects.

---

## Installation — Linux

1. **Install Node.js** (v18+):
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
   sudo apt-get install -y nodejs
   node -v
   npm -v
   ```
   (On other distros, use your package manager or https://nodejs.org instructions.)

2. **Copy the project** to a folder, e.g. `~/mc-bot`:
   ```bash
   cd ~
   mkdir mc-bot && cd mc-bot
   # copy/extract project files here
   ```

3. **Install dependencies**:
   ```bash
   npm install
   ```

4. **Edit the config**:
   ```bash
   nano config/config.json
   ```
   Update `server_ip`, `port`, `version`, `username`, `cracked_mode`. Save with `Ctrl+O`, exit with `Ctrl+X`.

5. **Start the bot**:
   ```bash
   npm start
   ```

---

## VPS Deployment with PM2 (Keep the Bot Running 24/7)

[PM2](https://pm2.keymetrics.io/) is a process manager that keeps your bot running in the background, restarts it if it crashes, and lets you view logs anytime — even after closing your SSH session.

### 1. Install PM2 globally
```bash
npm install -g pm2
```

### 2. Start the bot with PM2
From inside the project folder:
```bash
pm2 start bot.js --name mc-bot
```

### 3. Useful PM2 commands
```bash
pm2 status              # See if the bot is running
pm2 logs mc-bot          # View live console output
pm2 restart mc-bot       # Restart the bot
pm2 stop mc-bot          # Stop the bot
pm2 delete mc-bot        # Remove it from PM2's list
```

### 4. Make PM2 auto-start on VPS reboot
```bash
pm2 startup
pm2 save
```
`pm2 startup` prints a command — copy and run that command (it sets up a system service). `pm2 save` remembers which processes to restart automatically.

### 5. (Optional) Update the bot later
```bash
cd mc-bot
git pull          # or upload new files manually
npm install       # in case dependencies changed
pm2 restart mc-bot
```

---

## Chat Commands Reference

| Command | Description |
|---|---|
| `!ping` | Bot replies "Pong!" with current latency. |
| `!status` | Shows health, food, position, and current activity. |
| `!follow [player]` | Bot follows you (or the named player) continuously. |
| `!come` | Bot walks once to your current location. |
| `!stop` | Cancels following/movement immediately. |

---

## Troubleshooting

- **"Failed to load config/config.json"** — Check that the file exists and has valid JSON (no trailing commas, matching quotes).
- **Bot connects then immediately disconnects** — Double-check `version` matches the server exactly, and that `cracked_mode` matches the server's auth mode.
- **"ENOTFOUND" or connection refused** — Check `server_ip` and `port` are correct and the server is online.
- **Bot doesn't respond to commands** — Commands are case-insensitive but must start with `!` (e.g. `!ping`, not `ping`).
- **Premium/Microsoft servers (`cracked_mode: false`)** — On first run, Mineflayer will print a Microsoft device-login link/code in the console. Open it in a browser and sign in once; afterward it caches the session.

---

## Customization Ideas

- Change anti-idle timing in `utils/antiIdle.js` (the `20000 + Math.random() * 25000` line).
- Add permission checks (e.g. only allow certain usernames to use `!stop`) inside any command file.
- Add more commands for chest access, mining, building, etc. using Mineflayer's full API: https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md

---

## Tech Stack

- [Node.js](https://nodejs.org) (v18+ recommended)
- [Mineflayer](https://www.npmjs.com/package/mineflayer) — core bot library
- [mineflayer-pathfinder](https://www.npmjs.com/package/mineflayer-pathfinder) — used for `!follow` and `!come` movement
