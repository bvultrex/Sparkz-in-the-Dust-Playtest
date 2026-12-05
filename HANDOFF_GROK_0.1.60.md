# Grok handoff — Sparkz Playtest 0.1.60

2026-12-06, Europe/Warsaw. Onkel equipment hotfix on top of 0.1.59. Source fix 99fb1a96. Kettenbeine and Gatling can be unequipped independently; weapon cycling restored. Chassis pose follows legs only; standalone Gatling mounts separately and still spins/fires. Replacing the weapon hides the chassis gun. Camera lift and bone poses reset after removing tracked legs. Hireling firing follows the equipped gun.

All peers update to 0.1.60/protocol86, EOS bucket CHOBUTAI-86-. No save schema change. BUILD.json records exact build source. Public repository contains packages/documentation, not private source or credentials.

Native regression covers actual inventory changes, switching weapon reserves, independent model mounts, restored chassis/gun, spinup/reload, arena firing, save identity and work/boost. Script compilation and exported Windows runtime/LAN host-guest are checked by release helpers. Linux has no native test and Android has no new device test; retain debug-preview, controller/touch and unconfigured Android EOS Internet limits. No new Internet relay or stable60FPS claim.

Pre-existing project comments/import metadata/audit images and editor formatting remain outside this fix. Build helpers end in _0160.py. Never publish EOS configuration or signing keys separately.
