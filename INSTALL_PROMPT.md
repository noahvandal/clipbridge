# Agent install prompt

Copy everything inside the box below and paste it to your AI agent (Claude Code, etc.)
on the computer you want to add. It works on Windows, macOS and Linux.

````text
Install ClipBridge on this computer. It's my LAN clipboard-sync tool for the computers on my KVM switch. It runs in the background, syncs text and images with my other computers, and must start automatically at login.

Repo (private, mine): https://github.com/noahvandal/clipbridge

Steps:

1. Detect the OS. Clone the repo into the home folder as ~/ClipBridge (Windows: %USERPROFILE%\ClipBridge).
   It's private: use `gh repo clone noahvandal/clipbridge ~/ClipBridge` if the GitHub CLI is logged in. Otherwise run `gh auth login` or ask me how to authenticate. If ~/ClipBridge already exists, `git pull` instead.

2. Make sure Python 3.9+ is installed. If it isn't, tell me and suggest how to install it (Windows: python.org installer with "Add to PATH", or `winget install Python.Python.3.12`).
   Create a virtual environment at ~/ClipBridge/venv and install the requirements into it:
     python -m venv venv
     venv/bin/pip install --upgrade pip      (Windows: venv\Scripts\pip ...)
     venv/bin/pip install -r requirements.txt
   Linux only: also make sure `wl-clipboard` (Wayland) and/or `xclip` (X11) is installed. Ask before using sudo.

3. Ask me for the ClipBridge passphrase. It is the same on all my computers. Do NOT invent one and do NOT commit it anywhere.
   Write it to ~/.clipbridge.json as {"key": "<passphrase>"}, readable only by me (chmod 600 on macOS/Linux).

4. Set up autostart at login, using the venv's Python and the full path to clipbridge.py:
   - Windows: create a shortcut in the Startup folder (shell:startup) named "ClipBridge" whose target is
       "%USERPROFILE%\ClipBridge\venv\Scripts\pythonw.exe" "%USERPROFILE%\ClipBridge\clipbridge.py" --log "%USERPROFILE%\ClipBridge\clipbridge.log"
     with "Start in" set to %USERPROFILE%\ClipBridge. Then start it now by opening that shortcut.
     Windows Firewall: inbound TCP 47800 and UDP 47801 must be allowed on the Private profile. Ask me before adding the rules (it needs admin), e.g.
       New-NetFirewallRule -DisplayName "ClipBridge TCP" -Direction Inbound -Protocol TCP -LocalPort 47800 -Profile Private -Action Allow
       New-NetFirewallRule -DisplayName "ClipBridge UDP" -Direction Inbound -Protocol UDP -LocalPort 47801 -Profile Private -Action Allow
     Also check that the network connection's profile is "Private", not "Public".
   - macOS: create ~/Library/LaunchAgents/com.clipbridge.plist (Label com.clipbridge; ProgramArguments: ~/ClipBridge/venv/bin/python, -u, ~/ClipBridge/clipbridge.py, all as absolute paths; RunAtLoad true; KeepAlive true; StandardOutPath and StandardErrorPath ~/ClipBridge/clipbridge.log), then
       launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.clipbridge.plist
     If macOS asks to allow incoming connections or local network access for Python, tell me to click Allow.
   - Linux: create ~/.config/autostart/clipbridge.desktop (Type=Application, Name=ClipBridge,
     Exec=<abs path>/venv/bin/python <abs path>/clipbridge.py --log <abs path>/clipbridge.log). Start it now in the background with the same command (nohup ... &). Use the desktop autostart, not a systemd system service, because it needs the graphical session's clipboard.
     If ufw or firewalld is active, ask me before allowing TCP 47800 and UDP 47801 from the LAN.

5. Verify: wait ~10 seconds and read clipbridge.log. It should say "ClipBridge ... running" and, if my other computers are on, "Connected to <name>".
   If it never connects, check the firewall and whether the network blocks broadcast. As a fallback, ask me for another computer's LAN IP and add it to ~/.clipbridge.json as "peers": ["<ip>"], then restart ClipBridge.

6. Tell me what you did, where the log is, and how to stop or uninstall it.
````

## Updating later

On any computer: `cd ~/ClipBridge && git pull`, then restart ClipBridge
(macOS: `launchctl kickstart -k gui/$(id -u)/com.clipbridge`; Windows/Linux: log out and back in,
or end the python process and start it again).
