This project is a workspace for building and deploying visionOS apps to a physical Apple Vision Pro.

Prerequisites (already done):
- Xcode is installed with command line tools
- Apple ID is added in Xcode → Settings → Accounts
- Apple Vision Pro is paired and has Developer Mode enabled

Projects are cloned to ~/Projects/<repo-name>.
Bundle identifier prefix is derived at runtime from the signing certificate.

If a build fails on provisioning, show me the error.
If it fails on deployment target version, lower it to match the device's visionOS version in the project build settings.
