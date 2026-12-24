# ROM-specific patches

Hardware repos (`device/samsung/a12s`, `device/samsung/a12s-common`,
`vendor/samsung/a12s`, `vendor/samsung/a12s-common`, and
`kernel/samsung/exynos850`) track a single unified `android-17` branch.

Put minimal ROM-only overrides (product makefiles, SDK shims, etc.) under
`ROMS/<rom-name>/` as `.patch` files. `android_build_scripts` applies them
idempotently before `lunch`.
