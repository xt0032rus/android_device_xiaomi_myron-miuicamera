# Upstream adaptations — 2026-12-16

- Author: NullCode1337 <nullcode@lineageos.org>
  - Source: https://github.com/K90PM-Development/android_device_xiaomi_myron-miuicamera/commit/29e04b3008e7f0a18df33ab2368f1d247d706dab
  - myron-miuicamera: shims: Fix fenceFd double-close and fallback flexFormat
- Author: NullCode1337 <nullcode@lineageos.org>
  - Source: https://github.com/K90PM-Development/android_device_xiaomi_myron-miuicamera/commit/b77b72100b37d220d2703a2e76927f1683f5b126
  - myron-miuicamera: shims: Guard SurfaceTexture type and drop dead shim
- Author: NullCode1337 <nullcode@lineageos.org>
  - Source: https://github.com/K90PM-Development/android_device_xiaomi_myron-miuicamera/commit/82272be0f2e253a4e676eab6e63901fba701278f
  - myron-miuicamera: patches: Guard null state and timeout stuck lens switches

SurfaceTexture changes only: retain the existing shim and build definition.
Pro zoom guards and 1500 ms timeout adapted to c8/A and the single-float signature.
The original CN MrLin patch attribution is retained.
APK repacking and patch syntax checked; native compilation and device tests pending.
