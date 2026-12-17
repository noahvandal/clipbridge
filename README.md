# ClipBridge — shared clipboard for your KVM

Copy on one computer, switch the KVM, paste on the other. Works with **text and images**
across **macOS, Windows and Linux**.

The KVM only switches keyboard, mouse and video, so the clipboard has to travel over the
network instead. ClipBridge runs quietly on every computer. When you copy something, it
sends it (encrypted with your passphrase) to the other computers on your home network.
Nothing leaves your LAN.

- Computers find each other automatically. No IP addresses needed.
- Only computers that know your passphrase can send or receive. Traffic is AES-256 encrypted.
- Copies that password managers mark as secret (1Password, Bitwarden, KeePassXC, etc.) are **not** synced.
- If a computer is off or asleep, nothing breaks; it just misses that copy.

---

> **Easiest way to install:** open [INSTALL_PROMPT.md](INSTALL_PROMPT.md), copy the prompt,
> and paste it into your AI agent on the new computer. It installs everything and sets up autostart.

## 1. Install on each computer

Get the code onto each computer, e.g. `git clone https://github.com/noahvandal/clipbridge.git ~/ClipBridge`.

### Mac
```bash
python3 -m pip install --user cryptography pillow pyobjc-framework-Cocoa
```
If pip complains, run `python3 -m pip install --user --upgrade pip` first.

### Windows
Install Python from https://www.python.org/downloads/ and tick **"Add python.exe to PATH"**. Then in PowerShell:
```powershell
py -m pip install cryptography pillow
```

### Linux
```bash
sudo apt install python3-pip wl-clipboard xclip      # Fedora: sudo dnf install ...
python3 -m pip install --user cryptography pillow
```
(`wl-clipboard` covers Wayland desktops and `xclip` covers X11. Installing both is fine.)

## 2. First run: set the passphrase

On **each** computer, open a terminal in the folder with `clipbridge.py` and run:

```bash
python3 clipbridge.py          # on Windows: py clipbridge.py
```

It asks for a passphrase. **Use the same one on every computer.** It is saved in
`~/.clipbridge.json` (on Windows: `C:\Users\<you>\.clipbridge.json`).

When it says `Connected to <other computer>`, copy something and paste it on the other side.

> **Windows:** the first run shows a firewall prompt. Click **Allow** for *Private networks*.
> **Mac:** if asked whether Python may accept incoming connections, click **Allow**.

## 3. Start automatically at login

Do this after the passphrase is set.

### Mac (LaunchAgent)
Edit the path to `clipbridge.py` below, then paste it into Terminal:
```bash
SCRIPT="$HOME/clipbridge/clipbridge.py"
cat > ~/Library/LaunchAgents/com.clipbridge.plist <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.clipbridge</string>
  <key>ProgramArguments</key><array>
    <string>$(which python3)</string><string>$SCRIPT</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>/tmp/clipbridge.log</string>
  <key>StandardErrorPath</key><string>/tmp/clipbridge.log</string>
</dict></plist>
EOF
launchctl load ~/Library/LaunchAgents/com.clipbridge.plist
```
To stop it: `launchctl unload ~/Library/LaunchAgents/com.clipbridge.plist`

### Windows (Startup folder)
1. Press **Win+R**, type `shell:startup`, press Enter.
2. Right-click → **New → Shortcut**. For the location, enter (fix the path):
   ```
   pythonw.exe "C:\Users\<you>\clipbridge\clipbridge.py"
   ```
3. Name it `ClipBridge`. `pythonw` runs it without a console window.
   To start it now without logging out, double-click the shortcut.

### Linux (desktop autostart)
```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/clipbridge.desktop <<EOF
[Desktop Entry]
Type=Application
Name=ClipBridge
Exec=python3 $HOME/clipbridge/clipbridge.py
X-GNOME-Autostart-enabled=true
EOF
```

---

## Options

| Option | What it does |
|---|---|
| `--set-key` | Change the passphrase (then change it on every computer). |
| `--peer 192.168.1.20` | Add a computer by IP. Only needed if auto-discovery doesn't find it. Repeatable. |
| `--no-images` | Sync text only. |
| `-v` | Verbose logging, for troubleshooting. |

You can also put these in `~/.clipbridge.json`:
```json
{ "key": "your passphrase", "peers": ["192.168.1.20"], "no_images": false }
```

## Troubleshooting

- **It never says "Connected to …".** Some routers block broadcast discovery. Run it with
  `--peer <other computer's IP>` on each side, or add `"peers"` to the config file. Also
  check that the Windows firewall allowed it on *Private* networks. It uses TCP 47800 and UDP 47801.
- **"Ignored stale clipboard … check the clocks".** One computer's clock is more than 5
  minutes off. Turn on automatic time sync.
- **Linux: nothing gets copied.** Make sure `wl-clipboard` (Wayland) or `xclip` (X11) is installed.
- **Very large images** (over 40 MB) are skipped.
