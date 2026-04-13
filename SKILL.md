# AVP Builder: Deploy visionOS Apps with Claude Code

> Clone any visionOS repo from GitHub, build it, and deploy it to your Apple Vision Pro — entirely from the command line using Claude Code. Or build a native volumetric app from scratch.

## What This Does

Claude Code handles every stage of the visionOS development pipeline:

1. **Clone** a visionOS project from GitHub
2. **Configure** signing, bundle IDs, and deployment targets automatically
3. **Build** for the visionOS device
4. **Deploy** wirelessly to your Apple Vision Pro
5. **Create from scratch** — generate native volumetric RealityKit apps with no template

The only steps requiring you to wear the headset are the one-time device pairing and trusting the developer certificate.

---

## Prerequisites

- A **Mac** with **Xcode** installed (including command line tools)
- An **Apple ID** added in Xcode → Settings → Accounts (free account works)
- An **Apple Vision Pro** on the same Wi-Fi network as the Mac
- **Claude Code** installed

## One-Time Setup

These steps only need to be done once.

### 1. Pair the AVP with your Mac

You need to wear the headset for this step.

1. Open **Xcode → Window → Devices and Simulators** on the Mac
2. On the AVP: go to **Settings → General → Remote Devices**
3. Your Mac should appear in the list — tap to pair
4. Confirm the pairing code shown in Xcode

> **If the Mac doesn't appear:** restart the pairing daemon on the Mac:
> ```bash
> sudo killall remotepairingd
> ```
> Then recheck Remote Devices on the AVP. Also ensure Xcode's Devices & Simulators window is open — this is what triggers the Mac to advertise itself.

> **Note:** The AVP has no USB port. Wireless is the only pairing option.

### 2. Enable Developer Mode on the AVP

The Developer Mode toggle only appears *after* you've paired with Xcode.

1. On the AVP: **Settings → Privacy & Security → Developer Mode**
2. Toggle it on — the headset will restart
3. After reboot, confirm you want to enable Developer Mode

### 3. Trust the developer certificate (after first app install)

After deploying your first app, on the AVP go to:

**Settings → General → VPN & Device Management** → tap your certificate → **Trust**

This only needs to be done once per signing certificate.

---

## CLAUDE.md

Drop this into a working directory and point Claude Code at it:

```markdown
This project is a workspace for building and deploying visionOS apps to a physical Apple Vision Pro.

Prerequisites (already done):
- Xcode is installed with command line tools
- Apple ID is added in Xcode → Settings → Accounts
- Apple Vision Pro is paired and has Developer Mode enabled

Projects are cloned to ~/Projects/<repo-name>.
Bundle identifier prefix is derived at runtime from the signing certificate.

If a build fails on provisioning, show me the error.
If it fails on deployment target version, lower it to match the device's visionOS version in the project build settings.
```

---

## How It Works

Once the one-time setup is complete, just tell Claude Code what you want. For example:

> "Clone dougholland/Cubes from GitHub, build it, and deploy it to my Apple Vision Pro."

Claude Code will:

1. **Clone** the repo to `~/Projects/`
2. **Discover your signing identity** from the keychain:
   ```bash
   security find-identity -v -p codesigning
   security find-certificate -c "Apple Development: ..." -p | openssl x509 -noout -subject
   ```
3. **Find your AVP** in the device list:
   ```bash
   xcrun devicectl list devices
   ```
4. **Update the project** — set `DEVELOPMENT_TEAM`, `PRODUCT_BUNDLE_IDENTIFIER` (reverse-domain format), and adjust `XROS_DEPLOYMENT_TARGET` if needed
5. **Build targeting the physical device** (not generic platform — this ensures the provisioning profile includes the device UDID):
   ```bash
   xcodebuild -project App.xcodeproj -scheme App \
     -destination 'platform=visionOS,id=DEVICE_ID' \
     -allowProvisioningUpdates \
     CODE_SIGN_STYLE=Automatic \
     DEVELOPMENT_TEAM=TEAM_ID \
     build
   ```
6. **Install over Wi-Fi**:
   ```bash
   xcrun devicectl device install app \
     --device DEVICECTL_UUID \
     ~/Library/Developer/Xcode/DerivedData/App-*/Build/Products/Debug-xros/App.app
   ```

---

## Building From Scratch

Claude Code can also create native visionOS apps from scratch — no template or repo needed. For example:

> "Build me a volumetric app that shows a 3D Earth with live satellite cloud data."

This was tested successfully: Claude Code created a complete RealityKit volumetric app that:
- Downloads NASA Blue Marble texture at runtime
- Fetches live EUMETSAT satellite cloud imagery every 30 minutes
- Processes cloud data into a transparent overlay with brightness-based alpha
- Renders a textured, tilted, slowly rotating 3D globe
- Supports drag-to-spin gesture interaction
- Runs as a native volumetric window floating in your space

### Key lessons for from-scratch volumetric apps

When hand-crafting a visionOS project (without Xcode's "New Project" wizard), these are **required**:

1. **Info.plist must declare volumetric role:**
   ```xml
   <key>UIApplicationPreferredDefaultSceneSessionRole</key>
   <string>UIWindowSceneSessionRoleVolumetricApplication</string>
   ```
   Without this, the app launches but renders nothing.

2. **Assets.xcassets is required** — even if empty, include it with an `AppIcon.solidimagestack` structure (Front/Middle/Back layers).

3. **The pbxproj must reference the asset catalog** in both the file references and the Resources build phase.

4. **WindowGroup must use `.volumetric` style:**
   ```swift
   WindowGroup {
       ContentView()
   }
   .windowStyle(.volumetric)
   .defaultSize(width: 0.7, height: 0.7, depth: 0.7, in: .meters)
   ```

5. **`TextureResource(contentsOf:)` does not support remote URLs** — download image data with `URLSession` first, create a `CGImage`, then use `TextureResource(image:withName:options:)`.

6. **Drag gestures accumulate** — track the delta between frames, not the cumulative translation, or the object will spin wildly.

7. **Entities need `InputTargetComponent` and `CollisionComponent`** to receive gestures.

---

## Common Pitfalls

These are the issues we hit during development — Claude Code knows how to handle all of them, but they're worth knowing about:

| Problem | Cause | Fix |
|---------|-------|-----|
| `0xe8008012` provisioning error | Built with `generic/platform=visionOS` | Rebuild targeting the device by ID |
| Bundle ID rejected on install | Used non-reverse-domain format | Use `com.yourdomain.appname` |
| "Developer Mode is disabled" | Developer Mode not toggled on AVP | Settings → Privacy & Security → Developer Mode |
| "Device is passcode protected" | AVP is locked during build/install | Unlock the headset |
| Mac not visible in Remote Devices | Pairing daemon not advertising | `sudo killall remotepairingd` then retry |
| Developer Mode not in settings | Haven't paired with Xcode yet | Pair first — the toggle appears after |
| Volumetric app launches but shows nothing | Missing `UIWindowSceneSessionRoleVolumetricApplication` in Info.plist | Add the key to your Info.plist |
| Volumetric app launches but shows nothing | Missing Assets.xcassets | Add asset catalog with solidimagestack |
| Textures don't load from URLs | `TextureResource(contentsOf:)` only supports local files | Download with URLSession, create CGImage, then TextureResource |
| Drag gesture spins too fast | Using cumulative translation instead of per-frame delta | Track delta between frames |

## Deployment Target Compatibility

If a project targets a visionOS version newer than your device, lower `XROS_DEPLOYMENT_TARGET` in the pbxproj. Apps targeting older versions run fine on newer devices.

---

## Tested Apps

These have been successfully built and deployed to an Apple Vision Pro using this workflow:

| App | Source | Description |
|-----|--------|-------------|
| World | [bitrise-io/sample-apps-visionOS-HelloWorld](https://github.com/bitrise-io/sample-apps-visionOS-HelloWorld) | Apple's "World" sample — globe and solar system |
| Cubes | [dougholland/Cubes](https://github.com/dougholland/Cubes) | RealityKit demo with 3D objects, shadows, and collisions |
| WebEarth | Built from scratch | Volumetric 3D Earth with live satellite cloud data from [webearth.org](https://webearth.org) |

---

## Requirements Summary

| Component | Required |
|-----------|----------|
| Mac with Xcode | Yes |
| Apple Developer Program ($99/year) | No — free Apple ID works for device deployment |
| USB cable | No — AVP is wireless only |
| Wearing the headset | Only for initial pairing and certificate trust |
| Xcode GUI | Only for Devices & Simulators window during pairing |
| Claude Code | Yes |

---

Built with [Claude Code](https://claude.ai/code).
