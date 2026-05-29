# Release Notes - Hourly Pricing for ComEd

## [1.0.12] - (versionCode: 13)
### Improvements
- Refactored the main app screen to use a scrollable layout (`ScalingLazyColumn`), ensuring all content (price, timestamps, refresh button) is fully accessible without being cut off on smaller or round watch faces.
- Adjusted the splash screen icon size for better scaling and proportions.
- Moved preview and screenshot drawables to `drawable-nodpi` to prevent unintended density scaling.
- Updated lint suppressions for Wear OS tile preview and adaptive icon rules.
- Bumped Compose BOM, Wear Compose, coroutines, and Gradle wrapper to latest versions.

## [1.0.10] - (versionCode: 11)
### Improvements
- Refactored the main app screen to use a scrollable layout (`ScalingLazyColumn`), ensuring the current price and timestamps are fully accessible without text getting cut off on smaller or round watch faces.
- Adjusted the splash screen icon size for better scaling and proportions.

## [1.0.9] - (versionCode: 10)
### Fixes
- CICD cleanup, no prod changes

## [1.0.7] - (versionCode: 8)
### Fixes
- Fixed loading animation
- Fixed preview images
- Added missing drawables to keep.xml

## [1.0.5] - (versionCode: 6)
### Improvements
- Tile and complication picker labels are now shorter: "5-Min Price" and "Hourly Price".
- Complications now display a dedicated bolt icon in the picker instead of the app icon.
- Tile picker previews now show accurate tile screenshots instead of the app icon.
- Deduplicated string resources and consolidated label strings.

## [1.0.1] - (versionCode: 2)
### Improvements
- Added native debug symbols to improve crash reporting and diagnostics in the Google Play Console.

## [1.0.0] - (versionCode: 1)
### Initial Release (en-US)
Initial release of Hourly Pricing for ComEd for Wear OS!

#### Features
- **Live Pricing**: View current 5-minute spot prices and hourly averages.
- **Color-Coded Tiers**: Quickly identify price levels (Free, Normal, Elevated, High) at a glance.
- **Wear OS Surfaces**: Access prices via the main app, watch face complications, or a dedicated home screen tile.
- **Background Sync**: Automatically stay updated with price refreshes every 15 minutes.
- **Offline Fallback**: Access last known prices when network is unavailable.
