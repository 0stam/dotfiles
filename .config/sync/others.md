/usr/local/bin/start-sway

#!/bin/bash

# 1. Load your paths and Wayland variables (Fixes Wofi and Thunderbird)
if [ -f ~/.bash_profile ]; then
    source ~/.bash_profile
fi

# 2. Export portal variables (Fixes the systemd crash and Dark Mode)
export XDG_CURRENT_DESKTOP=sway
export XDG_SESSION_TYPE=wayland
export XDG_SESSION_DESKTOP=sway

# 3. Launch Sway with the NVIDIA flag
exec sway --unsupported-gpu

---

/usr/share/wayland-sessions/sway-nvidia.desktop

[Desktop Entry]
Name=Sway (NVIDIA)
Comment=An i3-compatible Wayland compositor
Exec=/usr/local/bin/start-sway
Type=Application
DesktopNames=sway;wlroots

---
