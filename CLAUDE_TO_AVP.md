# Deploying to Apple Vision Pro with Claude Code

A complete guide to building and deploying visionOS apps from the command line using Claude Code — no Xcode GUI required (mostly).

## Prerequisites

- **Mac** with Xcode installed (including command line tools)
- **Apple ID** added in Xcode → Settings → Accounts
- **Apple Vision Pro** on the same Wi-Fi network as the Mac

## One-Time Setup

### 1. Pair the AVP with your Mac

This is the trickiest part — you need to wear the headset for this step.

1. Open **Xcode → Window → Devices and Simulators** on the Mac
2. On the AVP: **Settings → General → Remote Devices**
3. Your Mac should appear — tap to pair
4. Confirm the pairing code shown in Xcode

> **Tip:** If the Mac doesn't appear, restart the pairing daemon on the Mac:
> ```bash
> sudo killall remotepairingd
> ```
> Then recheck Remote Devices on the AVP.

### 2. Enable Developer Mode on the AVP

This option only appears *after* pairing with Xcode.

1. On the AVP: **Settings → Privacy & Security → Developer Mode**
2. Toggle it on — the headset will restart
3. After reboot, confirm you want to enable Developer Mode

### 3. Identify your signing credentials

```bash
# Find your signing certificate
security find-identity -v -p codesigning

# Extract your Team ID (the OU field)
security find-certificate -c "Apple Development: you@email.com" -p | openssl x509 -noout -subject
```

Note the **Team ID** (OU field) — you'll need it for every build.

### 4. Find your AVP device identifiers

```bash
xcrun devicectl list devices
```

Note the **Identifier** (UUID) for `devicectl` commands, and run a test build to find the **xcodebuild device ID**:

```bash
xcodebuild -project YourApp.xcodeproj -scheme YourScheme \
  -destination 'platform=visionOS,name=YOUR AVP NAME' \
  -allowProvisioningUpdates build 2>&1 | grep "id:"
```

## Build & Deploy Workflow

### 1. Clone a repo

```bash
git clone https://github.com/user/repo.git ~/Projects/repo-name
```

### 2. Configure the project

In the `.xcodeproj/project.pbxproj`, update:

- **DEVELOPMENT_TEAM** → your Team ID
- **PRODUCT_BUNDLE_IDENTIFIER** → `com.yourdomain.appname` (must be reverse-domain format)

```bash
# Example using sed
cd ~/Projects/repo-name
sed -i '' 's/DEVELOPMENT_TEAM = .*/DEVELOPMENT_TEAM = YOUR_TEAM_ID;/' \
  YourApp.xcodeproj/project.pbxproj
sed -i '' 's/PRODUCT_BUNDLE_IDENTIFIER = .*/PRODUCT_BUNDLE_IDENTIFIER = com.yourdomain.appname;/' \
  YourApp.xcodeproj/project.pbxproj
```

### 3. Build targeting your AVP

```bash
xcodebuild -project YourApp.xcodeproj -scheme YourScheme \
  -destination 'platform=visionOS,id=YOUR_XCODEBUILD_DEVICE_ID' \
  -allowProvisioningUpdates \
  CODE_SIGN_STYLE=Automatic \
  DEVELOPMENT_TEAM=YOUR_TEAM_ID \
  build
```

> **Important:** Target the actual device (not `generic/platform=visionOS`) so the provisioning profile includes your AVP's UDID.

### 4. Install on the AVP

```bash
xcrun devicectl device install app \
  --device YOUR_DEVICECTL_UUID \
  ~/Library/Developer/Xcode/DerivedData/YourApp-*/Build/Products/Debug-xros/YourApp.app
```

### 5. Trust the developer certificate (first time only)

On the AVP: **Settings → General → VPN & Device Management** → tap your certificate → **Trust**

## Common Pitfalls

| Problem | Cause | Fix |
|---------|-------|-----|
| `0xe8008012` provisioning error | Built with `generic/platform=visionOS` | Rebuild targeting the device by ID |
| Bundle ID rejected | Used team ID as prefix (e.g., `TEAMID.app`) | Use reverse-domain format (`com.you.app`) |
| "Developer Mode is disabled" | Developer Mode not toggled on | Settings → Privacy & Security → Developer Mode |
| "Device is passcode protected" | AVP is locked | Unlock the headset |
| Mac not visible in Remote Devices | Pairing daemon stale | `sudo killall remotepairingd` |
| No USB-C port on AVP | It doesn't have one | Wireless pairing is the only option |

## Deployment Target Compatibility

If the project targets a visionOS version newer than your device, lower `XROS_DEPLOYMENT_TARGET` in the pbxproj to match your device version. Apps targeting older versions run fine on newer devices.

## What Claude Code Handles

With the right CLAUDE.md instructions, Claude Code can automate every step after the one-time setup:

1. Clone a repo
2. Inspect and configure project settings
3. Build for visionOS
4. Deploy to the AVP
5. Diagnose and fix build errors

The only steps requiring human interaction are wearing the headset (for pairing/trust) and unlocking the device.
