# Grok handoff — Sparkz Playtest 0.1.57

Date: 2026-12-04 (Europe/Warsaw). Private source branch codex/open-world-rostoede; build source commit 93c2a233f34de5a4d3277eb2afe8fa47d3a7e975. Public repository contains packages and release documentation, not the full project. Prior public release: 0.1.56 / protocol 79. New release: 0.1.57 / protocol 81, EOS bucket CHOBUTAI-81-. All desktop peers must update together.

## New since the published build

- Roads: broken asphalt, roadside clutter and vehicle wrecks. Existing contiguous Rostöde, Ringfilter and Titan scrapyard retained.
- Courier motorcycle: nine fixed part sources, eight groups (front/rear wheel are separate parts), shared saved construction state. Camp workshop at logical (280,350); assembly, vehicle management, recall. Four party slots remain player plus three; convoy and per-slot vehicles. No fuel system or mounted attacks added.
- Native motorcycle and rider poses: wheel motion, steering/lean/braking, mounting/dismounting and grip/foot IK. Capsule collision, safe exits and damage-driven dismount remain authoritative.
- Rendering: immutable dither shaders shared by code hash, fewer redundant server updates, exact navigation fills/broadphase, actor pose/AI work reduced. Windows defaults to Vulkan Mobile with OpenGL fallback. Linux retains Compatibility. Experimental separate render thread was rejected after a crash, never enabled in the release.
- Android ARM64 preview: real APK, landscape GLES3, matching EOSG 2.3.1 native dependencies and Java bootstrap. Two touch sticks, A interact, B dodge, X attack, Y character/inventory. Tap existing four HUD skills. Local movement/look vectors merge with physical input; touch cleanup on modal/focus/pause; emulated click-through suppression.

## Main source entry points

scripts/motorcycle_data.gd, motorcycle_runtime.gd, motorcycle_model.gd, motorcycle_rider.gd, motorcycle_workshop.gd; scripts/mobile_controls.gd, input_preferences.gd, player.gd, coop.gd, hud/container_hud.gd; scripts/camp_dither.gd, world_pattern_material.gd, open_world_combat_space.gd, native_enemy_view.gd, view_sampling.gd, world_shadows.gd and wall_visibility.gd. Existing network/save schemas and source integration are in those modules; do not infer a new protocol after this release without reading current code.

## Build and verification

Godot 4.7.2. tools/build_playtest_0157.py, verify_playtest_0157.py and package_playtest_0157.py reproduce exports, bounded regressions and package integrity checks. Windows runtime hooks exercise the actual shipped binary with isolated saves, actual native render, shared-world tests and two local processes. tools/prepare_android_preview.py builds the generated ignored Gradle tree without replacing Godot's activity; tools/audit_android_apk.py checks actual APK contents and launcher/ELF alignment. Signing keys remain local.

See BUILD.json, PRUEFUNG.json, FILES.sha256 in desktop ZIPs and SHA256SUMS.txt on the release. Package metadata records the actual source hash and pre-existing project/shared-atlas worktree deviations. Existing arena_enemy_actor.gd and titan_encounter.gd editor-only formatting is retained. The shipped runtime assertion checks 0.1.57.0; its inherited final console summary still says 0.1.56, which is a legacy diagnostic label, not the executable version.

## Explicit limits

The owner confirmed the first private controller APK starts on Galaxy S20+ 5G SM-G986B/DS / Android 13 / One UI 5.1. The release APK and later touch changes have not been accepted on-device. Bluetooth controller is available. Windows-forced touch UI captures and synthetic multitouch tests do not establish S20 ergonomics, thermals, lifecycle or sustained FPS. Not every editor, secondary combat action or turn-based timing flow is fully touch-ported.

Android has no embedded EOS product credentials; internet EOS login/crossplay is not configured. Desktop EOS game-client config is shipped through the existing desktop packaging workflow. Android-to-desktop LAN is an intended device test, not a confirmed crossplay result. No two-PC internet relay test, native Linux execution or Steam Deck hardware acceptance is claimed.

60 FPS remains a target. Prior short local release samples in the optimization pass were roughly 53–70 FPS depending on site, with p95 slower than 16.67 ms. No minimum-FPS, all-map or phone guarantee. Vulkan's measured development static memory was higher than OpenGL; shared shader objects are fewer, not a claim that overall RAM fell. No machine-specific shader binaries are shipped.

## Next useful tester feedback

Motorrad part collection/workshop and state after travel/save/load; four-slot convoy and local/network mount/exit; full-world shadows and longer sessions. Android: launch/load, text/safe margins, two sticks plus action/skill, releases, menus, suspend/resume and controller reconnect. Defer added puzzle scope until this playtest is evaluated, consistent with the user's priorities.
