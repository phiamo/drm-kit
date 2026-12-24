# drm-kit

DRM building blocks for native players: an Android **Widevine session** for Media3 and an iOS **FairPlay session** for `AVContentKeySession` (license, token, renewal, heartbeat and stream limits), plus **DRM identifier** helpers for Android and iOS. It's a Kotlin Android library and a Swift package, with no Capacitor dependency.

[![JitPack](https://jitpack.io/v/phiamo/drm-kit.svg)](https://jitpack.io/#phiamo/drm-kit)
[![CI](https://img.shields.io/github/actions/workflow/status/phiamo/drm-kit/ci.yml?style=flat-square)](https://github.com/phiamo/drm-kit/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/W8V527Q5YX)

## Part of the DWBN media stack

| | Project | What it does |
|---|---|---|
| 🎵 | [**capacitor-plugin-playlist**](https://github.com/phiamo/capacitor-plugin-playlist) · [`@dwbn/capacitor-plugin-playlist`](https://www.npmjs.com/package/@dwbn/capacitor-plugin-playlist) | Background audio playlists, lock screen, audio↔video handoff |
| 🎬 | [**capacitor-video-player**](https://github.com/phiamo/capacitor-video-player) · [`@dwbn/capacitor-video-player`](https://www.npmjs.com/package/@dwbn/capacitor-video-player) | Native fullscreen video with Media3 / AVPlayer, PiP, Chromecast and subtitles |
| 🔐 | **drm-kit** (this repo) · Swift Package Manager / JitPack | Widevine and FairPlay sessions and DRM identifiers that the host app plugs into both plugins |

The two plugins never depend on drm-kit. Each exposes a small provider hook (`AudioDrm.setProvider`, `VideoDrm.setProvider`). The **host app** adds drm-kit and registers one session class for both. Without DRM, the plugins behave exactly as before. The [audio ↔ video handoff guide](https://github.com/phiamo/capacitor-plugin-playlist/blob/main/docs/video-handoff.md#handoff-with-drm) shows all three working together.

## Status

| | Android | iOS |
|---|---|---|
| `DrmIdentifiers` (hex, UUID, FairPlay URI, Axinom key id/value) | ✅ | ✅ |
| Widevine session for Media3 (`WidevineSession`) | ✅ 0.5.0 | — |
| FairPlay session for `AVPlayer` (`FairPlaySession`) | — | ✅ 0.4.0 |
| Offline licences (`OfflineLicenseManager` / `FairPlayOfflineLicenseManager`) | ✅ 0.5.0 (device check pending) | ✅ 0.5.0 (device check pending) |

Current Android release: **0.5.0** (offline Widevine licences; streaming unchanged). Current iOS release: **0.5.0** (offline FairPlay licences; streaming unchanged). `1.0.0` will follow the first production DRM release.

Minimums are floors, not the only supported releases: **Android 7 (API 24) and later**, **iOS 15 and later**, including current iOS (iOS 18 through the current iOS). There is no upper cap.

## Install

drm-kit is not on npm. Apps pull it straight from the git tags.

**Android**: [JitPack](https://jitpack.io/#phiamo/drm-kit). Add it to the **app** module (`android/app/build.gradle`), not to a plugin:

```gradle
repositories { maven { url 'https://jitpack.io' } }
dependencies { implementation 'com.github.phiamo:drm-kit:0.5.0' }
```

**iOS**: Swift Package Manager. Add it to the **App** target in Xcode (File → Add Package Dependencies). Don't add it to a plugin's `Package.swift` or to `CapApp-SPM`, because Capacitor regenerates that file:

```swift
.package(url: "https://github.com/phiamo/drm-kit.git", from: "0.5.0")
```

## Usage

One session class serves both Capacitor plugins. It wraps `WidevineSession` and hands its `MediaDrmCallback` to Media3:

```java
@UnstableApi
public final class AppWidevineSession implements AudioDrmSession, VideoDrmSession {
  private final WidevineSession session;
  private final DrmSessionManager drmSessionManager;

  public AppWidevineSession(JSObject drm, Consumer<String> onError) {
    WidevineSession.Config config = new WidevineSession.Config(
      Api.tokenUrl(),                                  // absolute URLs, built by the app
      drm.getString("widevineLicenseUrl"),
      Api.heartbeatUrl(drm.getString("playbackSessionId")),
      drm.getString("playbackSessionId"),
      drm.getString("renewalCredential"),
      () -> Auth.currentAccessToken(),                 // read on every request
      () -> Auth.refreshAccessTokenBlocking(),         // once after a 401; null = no newer token
      StreamLimits.from(drm.getJSObject("streamLimit")) // mode + renewal/heartbeat intervals
    );
    session = new WidevineSession(config, new WidevineLicenseClient(config),
      new WidevineSession.NativeTaskScheduler(), error -> onError.accept(error.name()));
    drmSessionManager = new DefaultDrmSessionManager.Builder()
      .setUuidAndExoMediaDrmProvider(C.WIDEVINE_UUID, FrameworkMediaDrm.DEFAULT_PROVIDER)
      .setMultiSession(true)
      .build(session.createMediaDrmCallback());
  }

  @Override public void applyDrm(MediaItem.Builder b) {
    b.setDrmConfiguration(new MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID).build());
  }
  @Override public DrmSessionManager getDrmSessionManager() { return drmSessionManager; }
  @Override public void start() { session.start(); }       // starts renewal / heartbeat timers
  @Override public void setPlaying(boolean playing) { session.setPlaying(playing); }
  @Override public void release() { session.release(); }   // leave the DrmSessionManager to ExoPlayer
}
```

`Api`, `Auth` and `StreamLimits` stand for your own app code. `StreamLimits.from` builds a `StreamLimit(mode, renewalIntervalSeconds, heartbeatIntervalSeconds)` and falls back to `StreamLimit.MODE_NONE`. The full Capacitor host (DrmHost holder, JS→native token push, and iOS `MyFairPlaySession`) is in [docs/capacitor.md](./docs/capacitor.md).

Register the session class once in your `Application`:

```java
AudioDrm.setProvider(AppWidevineSession::new);
VideoDrm.setProvider(AppWidevineSession::new);
```

Errors reach the plugins as one of `blockedByStreamLimit`, `notEntitled`, `offlineDeviceLimit`, `expired`, `network` or `unknown` (`DrmPlaybackError`). Don't auto-retry `blockedByStreamLimit`. The token getter is called for every request, so a token your app refreshes also reaches long sessions.

When the API answers 401, drm-kit calls `refreshAuthorization` once and repeats the request if it returns a different, non-empty token. Otherwise the session ends with `expired`. drm-kit holds no SSO credentials itself.

Report play and pause through `setPlaying` (both plugins do this through their session interface). Buffering counts as playing.

- **iOS** stops renewals and heartbeats after 10 minutes of pause and makes up for them at once on play.
- **Android** keeps them running during pause, because ExoPlayer fails when it resumes on an expired key. After a sleep that delayed the timers, it renews at once on play.

`refreshAuthorization` and `setPlaying` are new in 0.5.0; `refreshAuthorization` is a required `Config` argument.

### iOS (FairPlay)

For Capacitor (`VideoDrm` / `AudioDrm` provider, dual `open` overloads), copy [docs/capacitor.md](./docs/capacitor.md). The snippet below is the non-Capacitor `AVPlayer` path.

`FairPlaySession` mirrors `WidevineSession`: same token, license, heartbeat and error contract, plus the descriptor's `fairplayCertificateUrl`. Route the asset's key requests through it before playback:

```swift
import DrmKit

let config = FairPlaySession.Config(
    tokenUrl: Api.tokenUrl(slug),                      // absolute URLs, built by the app
    licenseUrl: drm.fairplayLicenseUrl,
    certificateUrl: drm.fairplayCertificateUrl,
    heartbeatUrl: Api.heartbeatUrl(drm.playbackSessionId),
    playbackSessionId: drm.playbackSessionId,
    renewalCredential: drm.renewalCredential,
    authorization: { Auth.currentAccessToken() },       // read on every request
    refreshAuthorization: { await Auth.refreshAccessToken() }, // once after a 401; nil = no newer token
    streamLimit: StreamLimit(mode: drm.streamLimit.mode,
                             renewalIntervalSeconds: drm.streamLimit.renewalIntervalSeconds,
                             heartbeatIntervalSeconds: drm.streamLimit.heartbeatIntervalSeconds)
)
let session = FairPlaySession(config: config) { error in onError(error.rawValue) }
let asset = AVURLAsset(url: manifestUrl)
session.addContentKeyRecipient(asset)  // before the player item loads
player.replaceCurrentItem(with: AVPlayerItem(asset: asset))
session.start()                        // renewal / heartbeat timers
session.setPlaying(true)               // on every play / pause change
// … on teardown:
session.release()
```

Each key request (initial or renewing) fetches the application certificate once per session, builds the SPC, fetches a fresh `/drm-token` for the KID in the request's `skd://` URI (never from the SPC), POSTs the SPC with `X-AxDRM-Message` and returns the CKC. `axinom_csl` / `long_license` renew with `renewExpiringResponseData` at 70% of `renewalIntervalSeconds`, then every interval; `app_heartbeat` posts the heartbeat every `heartbeatIntervalSeconds`; `none` runs no timers. `contentIdentifierForm` picks the key URI Axinom sees (`.keyUri` as in the playlist, or `.axinomGuid`). The device pilot confirmed on 2026-09-28 (iPhone 7 against ferrix) that Axinom accepts `.keyUri` — Shaka Packager's default `skd://<kidHex>:<ivHex>` form — as-is. Production uses `.keyUri`; no packaging change was needed. FairPlay does not work on the simulator. The pilot app in [`pilot/`](./pilot) plays one descriptor on a device.

Plugin-side details: [playlist DRM](https://github.com/phiamo/capacitor-plugin-playlist/blob/main/docs/drm.md) · [video DRM](https://github.com/phiamo/capacitor-video-player/blob/main/docs/drm.md).

## Documentation

| | |
|---|---|
| [Key IDs and identifiers](./docs/identifiers.md) | Which KID to send to `/drm-token` on each platform, and `DrmIdentifiers` |
| [Capacitor host adapter](./docs/capacitor.md) | DrmHost + plugin (TS / Swift / Java) and `MyFairPlaySession` / `AppWidevineSession` |
| [Testing](./docs/testing.md) | Unit tests, CI, and the manual device matrix before a tag |

## Contributing

Work happens on `main`. Tag releases as `vX.Y.Z`: JitPack and SPM both build from the tag.

## License

[MIT](./LICENSE) © Philipp Mohrenweiser. Built for the DWBN apps.
