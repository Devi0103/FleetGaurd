# FleetGuard — Mobile Fleet Monitoring & Route Management System

FleetGuard is a native Android fleet intelligence and vehicle monitoring platform engineered with a sophisticated dark automotive command interface.

## Tech Stack & Architecture
- **Language**: Kotlin 1.9.24
- **UI Framework**: Native Android XML layouts with AndroidX, ViewBinding, and Material Components (M3)
- **Architecture**: Clean MVVM (Model-View-ViewModel) + Repository Pattern with Kotlin Coroutines & `StateFlow`
- **Design Tokens**: Automotive dark command palette:
  - Deep Midnight Navy: `#080D18` (`bg_midnight`)
  - Secondary Surface: `#111A2B` (`surface_navy`)
  - Elevated Cards: `#172338` (`surface_card`)
  - Primary Accent: `#438BFF` (`accent_blue`)
  - Secondary Accent: `#4DE2D0` (`accent_cyan`)
  - Text Primary: `#F3F6FC` (`text_primary`)
  - Status Indicators: Success (`#10B981`), Warning (`#F59E0B`), Critical (`#EF4444`)
- **Services Integration**:
  - Google Play Services Location & Google Maps SDK ready
  - Firebase Authentication & Cloud Firestore repository ready with fallback demo simulation

## Primary Destinations
1. **Command (`CommandFragment`)**: Executive fleet overview, active KPI metric cards, safety alert feed, and real-time vehicle status monitor with filter chips.
2. **Live Map (`LiveMapFragment`)**: Real-time GPS tracking and vehicle route polyline map.
3. **Routes (`RoutesFragment`)**: Route planning, dispatch logistics, and waypoint monitoring.
4. **Insights (`InsightsFragment`)**: Fuel economy, battery health diagnostics, and driver safety scores.
5. **Profile (`ProfileFragment`)**: Fleet manager settings, organization controls, and telemetry intervals.

## Opening in Android Studio
1. Open Android Studio.
2. Select **Open** and choose the `FleetGuard` folder (`D:\FleetGuard`).
3. Allow Gradle to sync.
4. Run on an Android 8.0+ (API 26+) physical device or emulator.
