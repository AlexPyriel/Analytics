# Changelog

## [2.0.2] - 2026-11-30

Patch release: the 2.0.1 changelog section opens with its summary. No code changes.

### Changed

- The 2.0.1 section of this changelog starts with a one-line summary of that release.
- README install examples point to the patch tags.

## [2.0.1] - 2026-11-29

Patch release: the services start in builds with managed code stripping, and the README GameAnalytics example is
corrected.

### Fixed

- README GameAnalytics example: progression statuses map by name instead of a cast that shifted them, purchase amounts
  round to cents instead of dropping one, and the calls match the current GameAnalytics Unity SDK.
- The services start under Medium and High managed code stripping: their constructors are marked `[Preserve]`,
  so VContainer can still create them after the Unity linker runs.

## [2.0.0] - 2026-11-06

Breaking release for projects on Zenject or Reflex. VContainer projects upgrade with no code changes.

### Changed

- `GDF.Analytics.Internal.AnalyticsService` is `public sealed`, so any DI container can bind it.

### Removed

- Zenject installer (`AnalyticsZenjectInstaller`) and Reflex installer (`AnalyticsReflexInstaller`). The README
  section "Using with Zenject / Reflex" shows the replacement bindings.

## [1.0.1] - 2026-11-02

### Changed

- **Breaking:** root namespace renamed from `Analytics` to `GDF.Analytics`. Consumers must update
  `using Analytics;` → `using GDF.Analytics;` (and the installer sub-namespaces similarly). The
  rename removes a conflict with Unity's built-in `UnityEngine.Analytics` namespace that could cause
  `IAnalyticsService` to silently resolve to the wrong type when both were in scope.

### Fixed

- VContainer installer compilation: added missing `using VContainer.Unity;` so `IInstaller`
  (which lives in `VContainer.Unity`, not `VContainer`) resolves. Without this fix the
  installer assembly failed with `CS0246`.

## [1.0.0] - 2026-11-02

Initial public release.

- `IAnalyticsService` facade exposing the full practical event surface: `TrackInfo` (overloads for 0, 1 and N parameters), `TrackError`, `TrackProgression`, `TrackPurchaseRevenue`, `TrackAdsRevenue`, `Init`.
- `IAnalyticsBackend` contract for vendor-side implementations (GameAnalytics, Firebase, mixpanel, PlayFab, custom endpoints).
- Composite `AnalyticsService` dispatches every event to every registered backend; per-backend exceptions are caught and logged so a vendor outage never breaks game code.
- `DebugAnalyticsBackend` default — logs structured events to the Unity console.
- DI installers for VContainer, Zenject and Reflex. Fluent `WithBackend` on the VContainer installer; subclass hook `BuildBackends` on the Reflex installer; `InstallerArgs` on the Zenject installer.
- EditMode tests cover dispatch, exception isolation, and dropped empty inputs.
