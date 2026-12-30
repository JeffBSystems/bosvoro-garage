# Windows / WSL2 installation and troubleshooting

## 1. Windows prerequisites

Use Windows 11 with WSL2, Ubuntu 24.04 LTS, a data-capable USB cable and Apple Devices from the Microsoft Store. Install Git.

In administrator PowerShell:

```powershell
wsl --install -d Ubuntu-24.04
wsl --update
wsl --list --verbose
```

Restart if requested. Create your Ubuntu user. Ensure the distribution uses WSL version 2. In Windows, edit `%USERPROFILE%\.wslconfig` (preserve existing settings):

```ini
[wsl2]
networkingMode=mirrored
```

Run `wsl --shutdown` and reopen Ubuntu.

In Ubuntu:

```bash
sudo apt update
sudo apt install -y git curl build-essential pkg-config libsqlite3-dev libssl-dev libusb-1.0-0-dev autoconf automake libtool
mkdir -p ~/Development
```

## 2. Swift, SDK and custom Xtool

Install Swift 6.2 or later for your Ubuntu release using https://www.swift.org/install/linux/ and the matching iPhoneOS SDK 26 or later through the Xtool setup workflow. See https://xtool.sh/ for upstream setup and Apple account provisioning instructions. Use the same Swift/SDK combination for building the custom fork and this app.

The maintainer uses a custom Xtool based on 1.25.0, installed as `xtool-custom`. Stock Xtool is not a verified substitute. The custom fork's source URL, exact revision and clean-machine build recipe have not yet been verified for publication; request them through GitHub Issues before attempting a fresh installation. Do not assume a repository named xtool-custom exists publicly.

The working environment also uses locally built libplist, libimobiledevice-glue, libtatsu, libusbmuxd and libimobiledevice under `~/.local/xtool-libs`, with sources under `~/Development/xtool-libs`. Exact revisions and build order need to be recorded from the maintainer's machine before this becomes a fully reproducible bootstrap. The custom Linux usbmuxd daemon is NOT needed for the Windows socket method.

Check your installation:

```bash
export PATH="$HOME/.local/xtool-libs/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/.local/xtool-libs/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
command -v xtool-custom
xtool-custom --version
swift --version
command -v idevice_id
command -v ideviceinfo
```

Follow the custom Xtool login/setup instructions using your own Apple ID. Never share credentials, signing keys or provisioning profiles.

## 3. USB connection: preferred, verified method

The iPhone stays attached to Windows, not passed through to Linux. Apple Devices supplies the Windows AppleMobileDeviceProcess socket on TCP port 27015; mirrored WSL networking makes it accessible at localhost.

If the phone was previously shared through usbipd-win, identify its BUSID in Windows PowerShell:

```powershell
usbipd list
# Only for the identified iPhone, if previously attached/shared:
usbipd detach --busid <BUSID>
# Run unbind as administrator:
usbipd unbind --busid <BUSID>
```

Replace <BUSID> with the actual value; do not copy it literally. If usbipd is not installed or the phone was never shared, skip these commands.

Unplug/reconnect the phone, unlock it, accept Trust and open Apple Devices. Confirm the phone is visible. In PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 27015 -State Listen
```

In Ubuntu, stop any old Linux usbmuxd daemon if running (this interrupts other Linux iPhone sessions):

```bash
sudo pkill -x usbmuxd || true
export USBMUXD_SOCKET_ADDRESS=127.0.0.1:27015
export PATH="$HOME/.local/xtool-libs/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/.local/xtool-libs/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
idevice_id -l
ideviceinfo -k ProductVersion
```

Both device checks must succeed before installation. Do not bind or attach the phone to WSL with usbipd for this method. Do not expose port 27015 to the LAN or internet.

## 4. Clone, build and install

```bash
cd ~/Development
git clone https://github.com/JeffBSystems/bosvoro-garage.git Bosvoro-Garage
cd Bosvoro-Garage
unset BG_HOST_TESTS
xtool-custom dev build
xtool-custom dev run --usb
```

For the maintainer's working anisette configuration, set:

```bash
export XTOOL_ANISETTE_URL=https://ani.iloader.app
xtool-custom dev run --usb
```

This is a third-party authentication service; use it only if you trust it. Prefer your own trusted setup. Never publish authentication data.

Enable Developer Mode if prompted and trust the developer in iOS Settings > General > VPN & Device Management if required. A free Apple ID normally requires periodic re-signing (about seven days). **Settings > App Signing** in the app shows the real date and can notify you before it expires.

The bundle ID in `xtool.yml` is `nl.bosvoroautomotive.garage`. Do not change it: iOS would see another app again, without your data.

### The extension for widgets and the Live Activity

Since V1.1 the package has a second product, `BosvoroGarageLive`, listed under `extensions` in `xtool.yml`. It draws the widgets, and live data on the Lock Screen and in CarPlay. It needs xtool 1.14 or newer. It gets its own App ID below that of the app, and a free Apple ID can register ten in seven days. `CFBundleShortVersionString` and `CFBundleVersion` must be the same in `AppInfo.plist` and `LiveInfo.plist`; a test checks that.

Since V1.2 the app and the extension also share an **App Group**, `group.nl.bosvoroautomotive.garage` in `App.entitlements`. It is the folder in which the app puts what the widgets show; your own data stays where it is. xtool registers the group with your Apple account at the first install and gives it a name with a code in it (`group.XTL-….nl.bosvoroautomotive.garage`); the app finds that name by itself. It accepts only these two names: a group of another app in the same profile is ignored, and without its own group the widgets stay empty. A free Apple ID may use one group per app. Keep `App.entitlements` free of comments: they can make signing fail. **The App Group has not yet been signed with `xtool-custom`.**

## 5. Updating

Export a full backup outside the app first. Keep the same signing identity and bundle ID where possible. Do not uninstall the existing app to update.

```bash
cd ~/Development/Bosvoro-Garage
git status
git pull --ff-only origin main
export USBMUXD_SOCKET_ADDRESS=127.0.0.1:27015
export PATH="$HOME/.local/xtool-libs/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/.local/xtool-libs/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
xtool-custom dev run --usb
```

Set the trusted anisette URL again if required. You can put the PATH, library path and socket exports in ~/.bashrc to persist them. Do not store credentials there.

## 6. Troubleshooting

| Symptom | Action |
| --- | --- |
| Connecting 100% hangs; asyncReadComplete message too large (65536 bytes, max 65535) | Previously observed with USBIPD. Detach/unbind the phone, reconnect to Windows Apple Devices and use TCP 27015. Root cause not established; no USB MTU patch required for the working workaround. |
| No device in idevice_id | Unlock/trust, check Apple Devices, Windows listener, mirrored networking, socket export and local libusbmuxd build. |
| Missing libusbmuxd-2.0.so.7 or libimobiledevice-glue-1.0.so.0 | Check local library installation and LD_LIBRARY_PATH. Do not create fake compatibility symlinks. |
| Provisioning 0%; missing X-Apple-I-MD-M | Check Xtool authentication and anisette configuration; the maintainer previously succeeded with the third-party endpoint above. |
| HTTP 409 during device provisioning | Check device registration and signing account; retry once if transient. |
| No library product found | unset BG_HOST_TESTS |
| Swift module version mismatch | Match Swift compiler and iPhoneOS SDK. |
| Bundle ID unavailable | Use an identifier registered to your own Apple team; changing it creates a separate app/data container. |
| The app installs, but no Live Activity appears | Check that `xtool/BosvoroGarage.app/PlugIns/BosvoroGarageLive.appex` exists, and iOS Settings > Apps > Bosvoro Garage > Live Activities. |
| Signing fails the first time with `An Application Group with Identifier … is not available` (code 35) | The app and the extension both register the group. Run the same command once more; the group exists by then. |
| Widgets say "Open Bosvoro Garage" | Open the app once. If it stays, look at Settings > Widgets in the app: it says so if the App Group is missing. |
| Bosvoro Garage is not in the list of widgets | Open the app once after installing, then restart the iPhone. Check that `BosvoroGarageLive.appex` is in the app. |
| App expired | Re-sign and reinstall without deleting the app. The date is under **Settings > App Signing**. |
| Build works but install fails | Collect the failing stage and sanitized error, check device trust and signing. |

## 7. Tests and support

Run host tests with `bash Scripts/test.sh --parallel`. See [Testing.md](Testing.md). Linux tests do not establish iOS or real OBD hardware compatibility.

Open an issue at https://github.com/JeffBSystems/bosvoro-garage/issues. Include OS/WSL, Swift, SDK, Xtool and iOS versions, commit SHA, exact failing command and sanitized error. Never include Apple ID, tokens, certificates, device IDs, VIN, licence plates or private vehicle data.

Verified maintainer environment on 25 December 2026: Ubuntu 24.04.5, WSL mirrored networking, iPhone iOS 27.0.1, custom Xtool and Windows Apple Devices socket. An earlier app installation succeeded. A fresh-machine bootstrap and current Beta hardware installation have not been independently reproduced.
