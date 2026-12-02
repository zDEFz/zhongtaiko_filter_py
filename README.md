# zhongtaiko_filter_py

`zhongtaiko_filter_py` is a minimal evdev-based input filter for ZhongTaiko [Pro] drum controllers.  
It grabs the raw input device and forwards only `D`, `F`, `J`, and `K` key events through a virtual input device, blocking other keys emitted by the drum.

This can prevent unwanted shortcuts and other stray keys from reaching applications. It cannot distinguish a phantom `D`, `F`, `J`, or `K` event from a legitimate hit, and it does not modify the drum firmware.

## 🛠️ How It Works

- Grabs the ZhongTaiko USB device exclusively using `/dev/input/by-id/...`
- Creates a clean virtual device (`/dev/uinput`) emitting only allowed keys
- Forwards only D/F/J/K key events; all others are silently discarded
- Runs automatically at user login as a `systemd` service with root permissions

## 🔐 Why Root?

This script needs root access to:
- Grab the physical input device
- Create a virtual input device using `uinput`

## 📦 Installation (AUR)

```bash
yay -S zhongtaiko_filter_py
# OR 
paru -S zhongtaiko_filter_py
```

## Disclaimer

This script is unofficial and not affiliated with ZhongTaiko or Bandai Namco. Use at your own risk.
