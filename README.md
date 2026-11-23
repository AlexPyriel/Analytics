# GDF Analytics

Vendor-agnostic analytics facade for Unity. Composite dispatch across pluggable backends
(GameAnalytics, Firebase, mixpanel, PlayFab, custom). Design events, errors, progression,
purchase revenue and ad revenue.

Package name: `com.gdf.analytics`
Assembly name: `GDF.Analytics`

## Features

- `IAnalyticsService` facade: `TrackInfo` (0, 1 or N params), `TrackError`, `TrackProgression`, `TrackPurchaseRevenue`, `TrackAdsRevenue`, `Init`.
- `IAnalyticsBackend` contract for vendor adapters; register one per vendor you ship.
- Composite dispatch: every event fans out to every backend. Per-backend exceptions are swallowed and logged — one vendor outage does not break the facade or neighbouring backends.
- `DebugAnalyticsBackend` default — logs every event into the Unity console (useful during prototyping and playtest).
- VContainer installer; public `sealed` `AnalyticsService` for any other DI container.
- Non-throwing API: empty event names, empty currencies and empty primary progression units are dropped with a warning rather than throwing on the caller.

## Requirements

- Unity `6000.0+`
- `jp.hadashikick.vcontainer` is required only when using the bundled installer.

## Installation (UPM via Git)

Add this dependency to `Packages/manifest.json`:

```json
"com.gdf.analytics": "https://github.com/AlexPyriel/Analytics.git#v2.0.1"
```

For development tracking (not recommended for production), use `#main` instead of a tag.

You can also install it from Unity Package Manager:

- `Window -> Package Manager -> + -> Add package from git URL...`
- `https://github.com/AlexPyriel/Analytics.git#v2.0.1`

## Usage

### 1. Register the facade with your backends

VContainer:

```csharp
using GDF.Analytics;
using GDF.Analytics.Installers.VContainer;
using VContainer;

protected override void Configure(IContainerBuilder builder)
{
    new AnalyticsVContainerInstaller()
        .WithBackend(new DebugAnalyticsBackend())
        .WithBackend(new GameAnalyticsBackend())    // vendor adapter you authored
        .Install(builder);
}
```

Other containers bind the public types directly; see [Using with Zenject / Reflex](#using-with-zenject--reflex).

### 2. Initialize at startup

```csharp
using GDF.Analytics;

_analytics.Init();
```

### 3. Fire events anywhere

```csharp
using GDF.Analytics;

_analytics.TrackInfo("level:completed", "level_id", "1_3");
_analytics.TrackProgression(EAnalyticsProgressionStatus.Complete, "world_1", "level_3");
_analytics.TrackPurchaseRevenue("USD", 4.99f);
_analytics.TrackAdsRevenue("USD", 0.012f);
_analytics.TrackError("checkout_sdk_timeout");
```

### 4. Author a vendor backend

Implement `IAnalyticsBackend` once per vendor. Minimal GameAnalytics shim, checked against the GameAnalytics
Unity SDK (`GameAnalyticsSDK` namespace):

```csharp
using System.Collections.Generic;
using GameAnalyticsSDK;
using GDF.Analytics;
using UnityEngine;

public sealed class GameAnalyticsBackend : IAnalyticsBackend
{
    public string Name => "GameAnalytics";

    public void Init() => GameAnalytics.Initialize();

    public void TrackInfo(string eventName, IReadOnlyList<string> paramNames = null, IReadOnlyList<string> paramValues = null)
        => GameAnalytics.NewDesignEvent(eventName);

    public void TrackError(string error)
        => GameAnalytics.NewErrorEvent(GAErrorSeverity.Warning, error);

    public void TrackProgression(EAnalyticsProgressionStatus status, string progression01, string progression02 = null)
    {
        if (progression02 == null)
            GameAnalytics.NewProgressionEvent(ToGameAnalytics(status), progression01);
        else
            GameAnalytics.NewProgressionEvent(ToGameAnalytics(status), progression01, progression02);
    }

    // Amount in cents. Round: 4.99f * 100 is 498.99997f, and a cast would drop a cent.
    public void TrackPurchaseRevenue(string currency, float price)
        => GameAnalytics.NewBusinessEvent(currency, Mathf.RoundToInt(price * 100f), "iap", "item", "shop");

    // GameAnalytics ad events carry no revenue amount; this records the impression only.
    public void TrackAdsRevenue(string currency, float price)
        => GameAnalytics.NewAdEvent(GAAdAction.Show, GAAdType.RewardedVideo, "network", "placement");

    // Map by name, never by cast: GAProgressionStatus starts with Undefined = 0, so a cast shifts every value.
    private static GAProgressionStatus ToGameAnalytics(EAnalyticsProgressionStatus status) => status switch
    {
        EAnalyticsProgressionStatus.Start => GAProgressionStatus.Start,
        EAnalyticsProgressionStatus.Complete => GAProgressionStatus.Complete,
        EAnalyticsProgressionStatus.Fail => GAProgressionStatus.Fail,
        _ => GAProgressionStatus.Undefined,
    };
}
```

## Assembly Definition Notes

`GDF.Analytics` is a dedicated runtime assembly. The VContainer installer lives in
`GDF.Analytics.Installers.VContainer` and compiles only when `jp.hadashikick.vcontainer` is installed.
`GDF.Analytics.Internal.AnalyticsService` is `public sealed` so any container can construct it.

## Using with Zenject / Reflex

The package ships only a VContainer installer. Other containers register the backend list and bind the
public service type directly.

Zenject (`MonoInstaller` or `Installer`):

```csharp
using System.Collections.Generic;
using GDF.Analytics;
using GDF.Analytics.Internal;

Container.BindInstance<IReadOnlyList<IAnalyticsBackend>>(new IAnalyticsBackend[]
{
    new DebugAnalyticsBackend(),
    new GameAnalyticsBackend(),
});
Container.Bind<IAnalyticsService>().To<AnalyticsService>().AsSingle();
```

Reflex (`IInstaller`):

```csharp
using System.Collections.Generic;
using GDF.Analytics;
using GDF.Analytics.Internal;

IAnalyticsBackend[] backends = { new DebugAnalyticsBackend(), new GameAnalyticsBackend() };
builder.AddSingleton(backends, typeof(IReadOnlyList<IAnalyticsBackend>));
builder.AddSingleton(typeof(AnalyticsService), typeof(IAnalyticsService));
```

## License

MIT. See `LICENSE.md`.
