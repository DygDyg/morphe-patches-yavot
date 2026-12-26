## [1.1.10-dev.1](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.9...v1.1.10-dev.1) (2026-12-26)

### 🐛 Bug Fixes

* Restore Yandex VoT player button on Morphe 2.6+ ([84577e2](https://github.com/DygDyg/morphe-patches-yavot/commit/84577e2e502c317ff6ea5105633769cc103cf316))

## [1.1.9](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.8...v1.1.9) (2026-12-09)

### 🐛 Bug Fixes

* Match Integrations row style with Yandex Translate icon ([b549c4b](https://github.com/DygDyg/morphe-patches-yavot/commit/b549c4bbbd186bc3aec4e06a022ba37b3a06ecf0))

## [1.1.8](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.7...v1.1.8) (2026-12-09)

### 🐛 Bug Fixes

* Move Yandex VoT settings to Morphe Integrations root ([5ff7873](https://github.com/DygDyg/morphe-patches-yavot/commit/5ff7873f766447646ca6253573d87dcf65e3fc0e))

## [1.1.7](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.6...v1.1.7) (2026-12-09)

### 🐛 Bug Fixes

* Adapt Yandex VoT add-on for Morphe 2.5+ settings and dialogs ([7f2a3bc](https://github.com/DygDyg/morphe-patches-yavot/commit/7f2a3bcc6d0ef67aa8480aec4d9b358c0ca9c366))

## [1.1.6](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.5...v1.1.6) (2026-11-26)

### 🐛 Bug Fixes

* Register Yandex VoT add-on on Morphe 2.4.0 ([8186ce1](https://github.com/DygDyg/morphe-patches-yavot/commit/8186ce15bad6680e9b3098930df30ce4098dce3e))

## [1.1.6](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.5...v1.1.6) (2026-11-26)

### 🐛 Bug Fixes

* Register the Yandex VoT add-on on Morphe 2.4.0. The host removed `CustomPlaybackSpeedPatch.getAdjustedBackgroundColor`, which failed the patch's finalize block, so the player button was never registered.

## [1.1.5](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.4...v1.1.5) (2026-11-26)

### 🐛 Bug Fixes

* Keep Yandex VoT button on-screen and enable it by default ([a184d24](https://github.com/DygDyg/morphe-patches-yavot/commit/a184d24cb86cc29465d808f505e33252133b3a00))

## [1.1.4](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.3...v1.1.4) (2026-11-26)

### 🐛 Bug Fixes

* Keep Yandex VoT player button on-screen with Morphe 2.4.0 ([5a2e5a7](https://github.com/DygDyg/morphe-patches-yavot/commit/5a2e5a78e22da8ad47ef2ac9ca5dde91659c24d8))

## [1.1.3](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.2...v1.1.3) (2026-11-20)

### 🐛 Bug Fixes

* Align patches plugin and deps with Morphe 2.3.0 for classes.dex ([df9d636](https://github.com/DygDyg/morphe-patches-yavot/commit/df9d636a82f5f42eb53a5c27c9cf74368317ad04))
* Build mpp without composite patcher to emit classes.dex ([f387382](https://github.com/DygDyg/morphe-patches-yavot/commit/f3873829c6f564654d4ca340d91ea3ff341e15f5))
* Emit classes.dex so Manager lists Yandex VoT patches ([7f7289b](https://github.com/DygDyg/morphe-patches-yavot/commit/7f7289b9f59654405782e786d2f7c2b0307ed6cb))

## [1.1.2](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.1...v1.1.2) (2026-11-20)

### 🐛 Bug Fixes

* Publish the real patches mpp, not javadoc ([cff9141](https://github.com/DygDyg/morphe-patches-yavot/commit/cff9141abdc8bf219c24ded83d9487621ef1f1f0))

## [1.1.1](https://github.com/DygDyg/morphe-patches-yavot/compare/v1.1.0...v1.1.1) (2026-11-20)

### 🐛 Bug Fixes

* Align release build pins and getReference import ([b9b5606](https://github.com/DygDyg/morphe-patches-yavot/commit/b9b560605ea7cca68e354d9cd9548d49a13085a2))
* Build releases against Morphe Patches v2.3.0 ([d540793](https://github.com/DygDyg/morphe-patches-yavot/commit/d540793ad981acac8e2199939756646eb51f5b07))
* Save Yandex VoT switches through their settings ([df93956](https://github.com/DygDyg/morphe-patches-yavot/commit/df93956bcbd188a2c9cd2ab136358815acc41c82))
* Use Consumer for PlayerType observer on Morphe 2.3.0 ([87b5047](https://github.com/DygDyg/morphe-patches-yavot/commit/87b5047f0ac5741cabcf2be925fea5808bdac220))

## [1.1.0](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.4...v1.1.0) (2026-08-22)

### 🐛 Bug Fixes

* Crash when opening the bottom sheet after the theme colors moved out of the library ([4067cd3](https://github.com/MarcaDian/morphe-patches-yavot/commit/4067cd396a4eb9ea6bee7374fd4f3b42008d7a17))
* Drop the redundant clamp from the Yandex VoT poll delay ([0048d0d](https://github.com/MarcaDian/morphe-patches-yavot/commit/0048d0db0208dbe47a5eac45190a0af808026fb7))
* Improve the Yandex VoT player button placement and countdown text ([af89a0d](https://github.com/MarcaDian/morphe-patches-yavot/commit/af89a0da676d54612b926ba1b32c79ac2a906373))
* Register the add-on listeners only once ([505e0cc](https://github.com/MarcaDian/morphe-patches-yavot/commit/505e0ccd85c80b934f710168a9498d4ca6cb8bf0))
* Resolve IDE warnings ([1e5256e](https://github.com/MarcaDian/morphe-patches-yavot/commit/1e5256e8392aaab876e548390e5b59c3012e3e82))
* Rework Yandex VoT timing, stop handling and new-video invalidation ([cae71fa](https://github.com/MarcaDian/morphe-patches-yavot/commit/cae71fa6ce27a3d39c65e8853694feacf359772c))

### ✨ New Features

* Verify the Morphe Patches host API before patching ([c0d1546](https://github.com/MarcaDian/morphe-patches-yavot/commit/c0d1546f83ebcc0e435647783292bd7d44f491c4))

## [1.1.0-dev.1](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.5-dev.1...v1.1.0-dev.1) (2026-08-22)

### 🐛 Bug Fixes

* Drop the redundant clamp from the Yandex VoT poll delay ([0048d0d](https://github.com/MarcaDian/morphe-patches-yavot/commit/0048d0db0208dbe47a5eac45190a0af808026fb7))
* Improve the Yandex VoT player button placement and countdown text ([af89a0d](https://github.com/MarcaDian/morphe-patches-yavot/commit/af89a0da676d54612b926ba1b32c79ac2a906373))
* Register the add-on listeners only once ([505e0cc](https://github.com/MarcaDian/morphe-patches-yavot/commit/505e0ccd85c80b934f710168a9498d4ca6cb8bf0))
* Resolve IDE warnings ([1e5256e](https://github.com/MarcaDian/morphe-patches-yavot/commit/1e5256e8392aaab876e548390e5b59c3012e3e82))
* Rework Yandex VoT timing, stop handling and new-video invalidation ([cae71fa](https://github.com/MarcaDian/morphe-patches-yavot/commit/cae71fa6ce27a3d39c65e8853694feacf359772c))

### ✨ New Features

* Verify the Morphe Patches host API before patching ([c0d1546](https://github.com/MarcaDian/morphe-patches-yavot/commit/c0d1546f83ebcc0e435647783292bd7d44f491c4))

## [1.0.5-dev.1](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.4...v1.0.5-dev.1) (2026-08-22)

### 🐛 Bug Fixes

* Crash when opening the bottom sheet after the theme colors moved out of the library ([4067cd3](https://github.com/MarcaDian/morphe-patches-yavot/commit/4067cd396a4eb9ea6bee7374fd4f3b42008d7a17))

## [1.0.4](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.3...v1.0.4) (2026-08-09)

### 🐛 Bug Fixes

* Add missing Russian translation for the live-stream error message ([1caed27](https://github.com/MarcaDian/morphe-patches-yavot/commit/1caed27290a0724ab187a034a19f8a338de427e0))
* Correct string keys for the button countdown timer text ([2473aec](https://github.com/MarcaDian/morphe-patches-yavot/commit/2473aecb72bec193a11e2943924119aebde13cb3))
* Remove unused strings and show summaries for VoT/live voices switches ([0cd2c86](https://github.com/MarcaDian/morphe-patches-yavot/commit/0cd2c868083dadd69144bb48aaa3f9d532daa800))
* Resolve IDE warnings ([f0a7b85](https://github.com/MarcaDian/morphe-patches-yavot/commit/f0a7b8564a50122e2a2e20241ac09d452962d00e))

## [1.0.3](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.2...v1.0.3) (2026-08-09)

### 🐛 Bug Fixes

* Stop the built-in voice-over translation when Yandex VoT starts, and vice versa ([498a21d](https://github.com/MarcaDian/morphe-patches-yavot/commit/498a21ded5542ebad4820619de5bd8be16886a73))

## [1.0.2](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.1...v1.0.2) (2026-08-07)

### 🐛 Bug Fixes

* Use more verbose error message if morphe patches were not included ([f16862f](https://github.com/MarcaDian/morphe-patches-yavot/commit/f16862f9514cdd215968b6b5bba244f0c40f9f66))

## [1.0.1](https://github.com/MarcaDian/morphe-patches-yavot/compare/v1.0.0...v1.0.1) (2026-08-07)

### 🐛 Bug Fixes

* Support CLI patching ([dc0914f](https://github.com/MarcaDian/morphe-patches-yavot/commit/dc0914f6fa4b2fc2cb05bb6ff68be161ca839e04))

## 1.0.0 (2026-08-02)

### ✨ New Features

* add Yandex VoT as add-on for Morphe Patches ([6b588a7](https://github.com/MarcaDian/morphe-patches-yavot/commit/6b588a718b392ed06e9de310dcdb2eac76f18fa1))
