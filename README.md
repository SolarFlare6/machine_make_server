# MachineMake Device Server

A Python implementation of the **Device Control Protocol (DCP v1.0)** server that bridges physical hardware (robots, Raspberry Pi boards, desktop/laptop PCs) with the **MachineMake** mobile application.

---

## Related Projects

This device server is part of the broader MachineMake ecosystem:

- **Quadruped Robot Project:** [Pi4_robot_quad](https://github.com/SolarFlare6/Pi4_robot_quad) — The Raspberry Pi 4 quadruped robot project that this device server is built for.
- **Mobile Controller App:** [MachineMake](https://github.com/SolarFlare6/MachineMake) — The companion Flutter mobile app used to discover, pair with, monitor, and control devices running this server.
- **Raspberry Pi Pico Server:** [Machine_make_server_for_pi_pico](https://github.com/SolarFlare6/Machine_make_server_for_pi_pico) — A lightweight Raspberry Pi Pico implementation of the MachineMake device server.

---

## How It Works

When started, the Device Server runs through a modular pipeline to discover local hardware, expose safe control tools, and communicate with connected clients:

1. **Hardware Scanning (`hardware_mapper/`)**
   - Scans the host for OS/CPU/RAM info, I2C devices (e.g., PCA9685 servo driver, MPU6050 IMU), USB devices, cameras, audio interfaces, and GPIO/PWM availability.
2. **Configuration & Auto-Detection (`auto_config.py`, `config.py`)**
   - Automatically infers the device profile (e.g., laptop/desktop PC vs. Raspberry Pi quadruped robot) from the hardware scan, or runs an interactive setup wizard, or loads a static `config/device_config.json`.
   - Generates and persists device identity and configuration in the `config/` directory.
3. **Capability & Tool Registration (`capability_mapper.py`, `tool_registry.py`)**
   - Converts detected hardware into structured capabilities and registers DCP tools (locomotion, servo control, WS281x RGB LEDs, audio/buzzer, camera, sensors, desktop mouse/keyboard/media controls, and OS power management).
4. **Transports & Discovery (`transports/`, `discovery.py`)**
   - **Wi-Fi (WebSocket):** Listens on TCP port `8765` by default for JSON DCP messages.
   - **Bluetooth (BLE):** Optional GATT peripheral transport with message fragmentation/reassembly.
   - **mDNS / DNS-SD:** Advertises the device on the local network as `_dcp._tcp.local.` so the MachineMake app can discover it automatically.
5. **Pairing, Auth & Safety Pipeline (`pairing.py`, `auth.py`, `device_agent.py`, `safety_manager.py`, `task_manager.py`)**
   - Supports **QR code**, **Wi-Fi**, and **Bluetooth** pairing, storing trusted clients in `config/trusted_devices.json`.
   - Every tool call passes through authentication, permission checks (`READ_ONLY`, `CONTROL`, `ADMIN`), argument validation, and safety checks (control ownership, busy-state prevention, value limits).
   - Long-running actions (like `walk` or `turn`) run asynchronously in `TaskManager` and stream `task_update` progress events.
6. **Live Telemetry (`main.py`, `event_manager.py`)**
   - Periodically broadcasts system telemetry (`cpu`, `ram`, `temp`/`cpu_temp`, `gpu`, `power_source`, `battery`, plus robot `imu` and `servos` data) to subscribed clients.
7. **Custom Robot Hardware Hooks (`robot_conf_fn.py`)**
   - For the quadruped robot setup, [`robot_conf_fn.py`](robot_conf_fn.py) provides dedicated action functions (`walk_forward`, `walk_backward`, `turn_left`, `turn_right`, `stand`, `sit`, `emergency_stop`, servo/LED/audio/camera helpers, etc.) where you can drop in your actual hardware driver calls.

---

## Requirements

### Software
- **Python 3.10+** (tested with Python 3.12)
- `pip` for installing dependencies

### Python Dependencies (`requirements.txt`)
Install all core dependencies with:

```bash
pip install -r requirements.txt
```

Core packages included in `requirements.txt`:
- `websockets>=12.0` — WebSocket DCP server transport
- `cryptography>=42.0.0` — Authentication and pairing security
- `zeroconf>=0.131.0` — mDNS local network discovery/advertising
- `psutil>=5.9.0` — Real-time CPU, RAM, and battery telemetry
- `pyautogui>=0.9.54` — Desktop virtual mouse, keyboard, and media controls
- `qrcode>=7.4.2` & `pillow>=10.0.0` — Pairing QR code generation (terminal ASCII + PNG)
- `smbus2>=0.4.3` — *(Optional)* Real I2C bus scanning on Linux/Raspberry Pi

### Optional Platform Packages
- **Bluetooth / BLE (Windows):** `winrt-windows-devices-bluetooth`, `winrt-windows-devices-bluetooth-genericattributeprofile`
- **Bluetooth / BLE (Linux / Raspberry Pi):** `bluezero` or `dbus-next`
- **NVIDIA GPU Utilization:** `nvidia-ml-py` / `pynvml` or `nvidia-smi` (used only for GPU load %, not CPU temperature)

### Network / OS Permissions
- Allow inbound TCP traffic on port **`8765`** (or your custom `--port`) and UDP port **`5353`** (mDNS) through your firewall if connecting from the mobile app over Wi-Fi.
- On Raspberry Pi, enable **I2C** (`sudo raspi-config`) if using `smbus2` to scan PCA9685/MPU6050 chips.

---

## How to Run It

### 1. Install Dependencies
```bash
cd device_server
pip install -r requirements.txt
```

### 2. Start the Server
```bash
python main.py
```

By default, the server starts on WebSocket port `8765`, advertises over mDNS, and opens an interactive terminal console.

### 3. Common Startup Modes & CLI Flags

| Flag | Description |
| :--- | :--- |
| `--qr` | Generate and display a pairing QR code immediately on startup |
| `--qr-name <name>` | Set the client label for the startup QR code (default: `"Mobile App"`) |
| `--port <port>` | Set the WebSocket server port (default: `8765`) |
| `--robot` | Force Quadruped Robot mode and write the quadruped config to `config/device_config.json` |
| `--no-robot` | Disable forced quadruped robot mode |
| `--auto-detect` | Automatically detect hardware and save configuration |
| `--setup` | Launch the interactive initial setup wizard |
| `--device-id <id>` | Set an explicit device ID (e.g., `quadruped-pi-01`) |
| `--name <name>` | Set a custom device display name |

**Examples:**
```bash
# Run in Quadruped Robot mode and immediately show a QR code to pair with the app
python main.py --robot --qr

# Run the interactive device setup wizard
python main.py --setup

# Run on a custom port with a custom name
python main.py --port 9000 --name "My Quadruped"
```

You can also toggle default startup behavior directly at the top of `main.py`:
```python
automatic_detection = True   # True: auto-detect hardware; False: load static device_config.json
is_robot_project = False     # True: always configure and run in Quadruped Robot mode
```

---

## Interactive Console Commands

While the server is running in an interactive terminal, type commands at the `[server]> ` prompt:

- `qr [name]` — Generate a one-time pairing QR code (prints ASCII QR in terminal and saves `qr_pairing.png`).
- `devices` — List paired devices in the trust store and currently active sessions.
- `status` — Show device ID, name, profile, and active session count.
- `help` — Show available console commands.
- `exit` / `quit` — Gracefully shut down the server.

You can also generate a standalone pairing QR code without starting the main loop using `qr_tool.py`:
```bash
python qr_tool.py
```

---

## Project Structure

```text
device_server/
├── main.py                         # Entry point, server lifecycle, telemetry loop, interactive console
├── dcp_handler.py                  # DCP v1.0 JSON message router (standard + mobile app envelopes)
├── device_agent.py                 # Auth -> permission -> validation -> safety -> execution pipeline
├── tool_registry.py                # Registers robot, sensor, desktop, and system power tools
├── capability_mapper.py            # Maps hardware scan results into DCP capabilities
├── auto_config.py                  # Hardware-based profile inference & setup wizard
├── config.py                       # Loads/saves config/device_config.json
├── identity.py                     # Persistent device ID, name, and profile
├── robot_controller.py             # High-level quadruped controller (locomotion, servos, LEDs, audio, IMU)
├── robot_conf_fn.py                # User-editable hardware hook functions for quadruped actions
├── desktop_controller.py           # Mouse, keyboard, media, and lock controls for PC/Mac hosts
├── system_power.py                 # Cross-platform shutdown/reboot handler (Windows/macOS/Linux)
├── pairing.py                      # Wi-Fi, Bluetooth, and QR code pairing manager
├── auth.py                         # Challenge-response authentication and TrustStore
├── session.py                      # Connected client sessions and control ownership
├── safety_manager.py               # Runtime safety constraints and busy-state enforcement
├── task_manager.py                 # Async long-running task runner and progress updates
├── event_manager.py                # Pub/sub event broadcaster (telemetry, task updates)
├── discovery.py                    # mDNS (_dcp._tcp.local.) service advertiser
├── qr_tool.py                      # Standalone CLI utility for generating pairing QR codes
├── example_client.py               # Example DCP client for testing
├── test_pairing_and_bluetooth.py   # Unit test suite
├── requirements.txt                # Python dependencies
├── hardware_mapper/                # Modular OS, I2C, USB, camera, audio, and interface detectors
├── transports/                     # WebSocket (Wi-Fi) and Bluetooth (BLE) transport layers
└── config/                         # Server-generated runtime configs (auto-created)
    ├── device_config.json          # Active device profile, physical hardware config, safety limits
    ├── device_identity.json        # Persistent device UUID & identity metadata
    ├── trusted_devices.json        # Paired mobile clients and permissions
    └── active_qr_pairings.json     # Temporary active QR pairing codes
```

---

## Running Tests

Run the built-in unit test suite from the `device_server` directory:

```bash
python -m unittest discover -s . -p "test_*.py"
```
