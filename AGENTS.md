# AGENTS.md

- English only. Compact. No secrets, tokens, person names, or host addresses.
- Scope: issues and tests for `device-xiaomi-laurel` only.
- Shared kernel changes belong in `omnipha/linux-sm61x5`. Package changes belong in `ports`. Build definitions belong in `images`.
- Since 2026-12-08 Debian is the target userspace; APKBUILD, Alpine and postmarketOS are the old path. Do not present old recipes as finished Debian packaging or relabel measured results; changing the target does not change status or release.
- UI source belongs in `omnipha/deck` (shell, Phosh fork), `omnipha/keel` (Wayland compositor, Phoc fork) and `omnipha/rudder` (on-screen keyboard, Stevia fork). These are the target sources. The recorded `ui: partial` is upstream Weston/Phosh on the test image; do not call that result deck, keel or rudder, and do not claim those packages were tested here.
- Never commit firmware blobs, credentials, or a full kernel tree.
- Link every cross-repo issue and pull request. Do not duplicate work.
- Device supervisor registration is separate. Nothing in this repo adds it to the main-host allowlist or auto-claims its issues.
