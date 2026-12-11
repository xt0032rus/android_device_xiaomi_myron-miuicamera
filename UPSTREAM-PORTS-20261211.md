# Upstream sources for December 2026 adaptations

- Author: NullCode1337 <contact.nullcode@proton.me>
  - Commit: https://github.com/K90PM-Development/android_device_xiaomi_myron-miuicamera/commit/b2c92e42a7995c9e7d7cb3afed8a200dc6a59774
  - Subject: myron-miuicamera: Fix slow motion recording on OS4

Adaptations: preserve local product configuration; gate existing eSIM interfaces;
use the current camera classes2 layout and callback registers.
4K120 includes the subsequent slow-motion compatibility fix.
Device validation of camera modes is still required.
