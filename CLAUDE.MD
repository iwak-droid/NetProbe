NetProbe — Project Instructions

Project Overview

NetProbe is a native Android network diagnostics application.

Repository: iwak-droid/NetProbe

Technology

- Rust: primary processing core.
- Kotlin: Android integration.
- Jetpack Compose: user interface.
- Gradle: Android build.
- Cargo: Rust build.
- GitHub Actions: automated APK builds.

Main Features

1. Live download and upload monitoring.
2. Network traffic graphs.
3. Wi-Fi SSID information.
4. Mobile network detection.
5. Internet connectivity status.
6. Local and public IP information.
7. Gateway and DNS information.
8. Network latency diagnostics.
9. Automatic network switching detection.

Monitor only the current Android device connection. Do not scan other LAN devices.

Architecture Rules

- Keep Rust core independent from Android UI.
- Use Android APIs for platform-specific information.
- Use JNI or UniFFI for integration.
- Never fabricate network information.
- Handle unavailable permissions gracefully.

Development Rules

- Work incrementally.
- Inspect existing files before modifying them.
- Never regenerate the entire project unnecessarily.
- Avoid unnecessary dependencies.
- Explain important architectural decisions briefly.
- Test modified components.
- Never claim successful builds without actual build evidence.

Token Efficiency

- Read only relevant files.
- Avoid repeating project descriptions.
- Modify only necessary files.
- Prefer concise responses.
- Use compact summaries between development sessions.
- Do not repeatedly regenerate unchanged code.

Android Compatibility

Target Android 8.0+ where supported.
Respect Android permission and background execution restrictions.

Release Requirements

- Functional Android APK.
- Buildable source code.
- GitHub Actions workflow.
- README documentation.
- Privacy-conscious implementation.
