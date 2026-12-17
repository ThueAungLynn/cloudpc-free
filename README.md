# CloudPC Free – Ubuntu Desktop on GitHub Codespaces

A browser-accessible Ubuntu graphical desktop running inside GitHub Codespaces using XFCE, TigerVNC, and noVNC.

## 1. Project Overview

| Component | Configuration |
|---|---|
| Cloud environment | GitHub Codespaces |
| Operating system | Ubuntu |
| Desktop environment | XFCE |
| VNC server | TigerVNC |
| Browser access | noVNC |
| Desktop resolution | 1280 × 800 |
| VNC port | 5901 |
| Browser port | 6080 |
| Default VNC password | `vscode` |

## 2. Dev Container Configuration

File location:

```text
.devcontainer/devcontainer.json
```

Configuration:

```json
{
  "name": "CloudPC Free",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/desktop-lite:1": {
      "password": "vscode",
      "webPort": "6080",
      "vncPort": "5901"
    }
  },
  "forwardPorts": [6080, 5901],
  "portsAttributes": {
    "6080": {
      "label": "Ubuntu Desktop",
      "onAutoForward": "openBrowser"
    },
    "5901": {
      "label": "VNC Server"
    }
  },
  "hostRequirements": {
    "cpus": 4
  }
}
```

## 3. Install Required Packages

Open the Codespaces terminal and run:

```bash
sudo apt update

sudo apt install -y \
  xfce4 \
  xfce4-terminal \
  tigervnc-standalone-server \
  novnc \
  websockify \
  dbus-x11
```

## 4. Configure VNC Startup

Create the VNC configuration directory:

```bash
mkdir -p ~/.vnc
```

Create the startup script:

```bash
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
EOF
```

Make the script executable:

```bash
chmod +x ~/.vnc/xstartup
```

## 5. Configure VNC Password

Create the password file:

```bash
echo "vscode" | vncpasswd -f > ~/.vnc/passwd

chmod 600 ~/.vnc/passwd
```

**Security:** Change the example password to a strong, private password before using this setup for anything sensitive.

## 6. Start Ubuntu Desktop

Start the VNC server:

```bash
vncserver :1 -geometry 1280x800 -depth 24 -localhost no
```

Check the VNC server:

```bash
vncserver -list
```

Expected configuration:

- Display: `:1`
- VNC port: `5901`
- Server: `Xtigervnc`

## 7. Start noVNC Browser Access

Open a second terminal in Codespaces.

Run:

```bash
websockify --web=/usr/share/novnc/ 6080 localhost:5901
```

Keep this terminal running.

The browser server should now be accessible through port 6080.

## 8. Open Ubuntu Desktop in Chrome

1. Open your GitHub Codespaces editor.
2. Find the bottom panel.
3. Select the **Ports** tab.
4. Find port `6080`.
5. Click the globe icon to open the forwarded address.
6. If you see a directory listing, open `vnc.html`.

Alternatively, append `/vnc.html` to your forwarded port URL.

Example:

```text
https://YOUR-CODESPACE-URL-6080.app.github.dev/vnc.html
```

On the noVNC page:

1. Click Connect.
2. Enter your VNC password.
3. Click Connect again if required.
4. Wait for XFCE to load.

You should now see the Ubuntu graphical desktop.

## 9. Check Services

Check the VNC server:

```bash
vncserver -list
```

Check listening ports:

```bash
sudo ss -tulpn | grep -E '5901|6080'
```

Test browser access:

```bash
curl -I http://localhost:6080/vnc.html
```

Check desktop processes:

```bash
ps aux | grep -E 'Xtigervnc|xfce|websockify'
```

## 10. Restart Desktop

Stop the existing VNC session:

```bash
vncserver -kill :1
```

Start it again:

```bash
vncserver :1 -geometry 1280x800 -depth 24 -localhost no
```

If the browser server is not running, open a second terminal:

```bash
websockify --web=/usr/share/novnc/ 6080 localhost:5901
```

## 11. Troubleshooting

### Problem: HTTP ERROR 502

Check whether port 6080 has a running service:

```bash
curl -I http://localhost:6080
```

If connection is refused, start websockify.

### Problem: VNC server immediately exits

Check the startup script:

```bash
cat ~/.vnc/xstartup
```

Make sure it contains:

```bash
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
```

Then:

```bash
chmod +x ~/.vnc/xstartup
```

Check VNC logs:

```bash
ls -la ~/.vnc/
```

### Problem: Directory listing appears

Open:

```text
/vnc.html
```

instead of the root directory.

### Problem: Connection refused on port 5901

Check:

```bash
vncserver -list
```

Restart the VNC server if necessary.

### Problem: Port 6080 does not appear

Open the Codespaces Ports panel and use **Add Port** to forward port `6080`.

## 12. Stop CloudPC Desktop

Stop VNC:

```bash
vncserver -kill :1
```

Stop websockify using:

```text
Ctrl + C
```

in the terminal where it is running.

## 13. Current Architecture

```text
GitHub Codespaces
       |
       v
 Ubuntu Container
       |
       v
   XFCE Desktop
       |
       v
 TigerVNC Server
    Port 5901
       |
       v
   Websockify
    Port 6080
       |
       v
      noVNC
       |
       v
 Google Chrome Browser
```

## 14. Important Notes

- This configuration currently uses manual service startup.
- VNC and websockify must be started when the Codespace is restarted.
- A Codespace may stop when idle or when its usage limits are reached.
- GitHub Codespaces usage is subject to account allowances and billing.
- Port visibility should remain Private.
- Do not expose your VNC password or use a weak password.
- This project is a cloud development desktop, not a guaranteed permanently running VPS.

## 15. Future Improvements

- Automatic desktop startup.
- Automatic VNC and noVNC service management.
- Persistent storage.
- Browser-based file management.
- Firefox installation.
- Additional development tools.
- Resource monitoring.

---

**Project:** CloudPC Free  
**Platform:** GitHub Codespaces  
**Desktop:** Ubuntu + XFCE  
**Remote Access:** noVNC + TigerVNC
