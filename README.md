# ios-icon-forge
One-shot utility: compiles an iOS `AppIcon.xcassets` into `Assets.car` on a macOS runner,
for app builds produced on Linux (xtool toolchain). Output artifact: `Assets.car` + the
partial Info.plist with the icon keys.
