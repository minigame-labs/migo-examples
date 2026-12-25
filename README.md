> 中文: [README.zh-CN.md](README.zh-CN.md)

# Migo Examples

Host integration examples for [Migo](https://github.com/minigame-labs/migo-runtime), a native
HTML5 / mini-game runtime.

Supported platforms:

| Directory | Host |
|---|---|
| [`android-java/`](android-java/) | Android, Java/Kotlin SDK |
| [`linux-cmake/`](linux-cmake/) | Linux, C ABI through CMake |
| [`windows-cmake/`](windows-cmake/) | Windows, C ABI through CMake |
| [`openharmony/`](openharmony/) | OpenHarmony, C ABI through an ArkUI XComponent |
| [`apple-swift/`](apple-swift/) | iOS and macOS, Swift through `MigoGameView` |

Game content lives in [`games/`](games/), one directory per game. A game
directory holds `game.js` (entry point) and `game.json`. Every host example
runs `demo`; the Android, Linux and Windows ones also take another game by name.
`wx-adapter-demo` runs on Android only (see its [README](games/wx-adapter-demo/README.md)).

## Runtime version

Each platform is pinned to its own release, because Migo publishes them
separately:

| Platform value | Pin file |
|---|---|
| `android-aar` | [`migo-version.txt`](migo-version.txt) |
| `linux-sdk` | [`migo-linux-version.txt`](migo-linux-version.txt) |
| `windows-sdk` | [`migo-windows-version.txt`](migo-windows-version.txt) |
| `ohos-sdk` | [`migo-ohos-version.txt`](migo-ohos-version.txt) |
| `apple-sdk` | [`migo-apple-version.txt`](migo-apple-version.txt) |

## Downloads

Every release tag `vX.Y.Z` -- the runtime release the pins name -- publishes one
self-contained zip per host directory on
[Releases](https://github.com/minigame-labs/migo-examples/releases) and on the
[download page](https://minigame-labs.com/download.html) (with a mainland
mirror): the directory, the games it loads, and the scripts below. Checksums are
in `SHA256SUMS.txt`, and each zip's build provenance verifies with
`gh attestation verify <zip> -R minigame-labs/migo-examples`.
`scripts/package-release.sh` builds them, and CI runs it on every change.

## Getting the runtime

```bash
bash scripts/resolve-migo-artifact.sh android-aar android-java/libs/migo.aar
```

This downloads the release asset for the `android-aar` platform from the
release named in `migo-version.txt`, then verifies it against that release's
published attestation before writing it to the destination path.

To build against a local Migo checkout instead of a release:

```bash
MIGO_LOCAL_REPO=/path/to/migo \
  bash scripts/resolve-migo-artifact.sh android-aar android-java/libs/migo.aar
```

Local mode resolves `platforms/android/dist/migo-<profile>-debug.aar` from
that checkout, built there with:

```bash
bash scripts/build-aar.sh debug --product-profile <profile>
```

Environment variables read by `resolve-migo-artifact.sh`:

| Variable | Effect |
|---|---|
| `MIGO_LOCAL_REPO` | Path to a local Migo checkout; switches to local mode. |
| `MIGO_PROFILE` | Product profile to resolve, in both modes (default `full`). |
| `MIGO_ARCH` | Architecture to resolve, for `linux-sdk`, `windows-sdk` and `ohos-sdk` (default `x86_64`); ignored by `android-aar`. |
| `GITHUB_TOKEN` | Bearer token sent on GitHub API/download requests in default mode. |

Platform values are `android-aar`, `linux-sdk`, `windows-sdk`, `ohos-sdk` and
`apple-sdk`.
The three SDK kinds each ship one tarball per architecture rather than a
universal package, which is what `MIGO_ARCH` selects between; `android-aar`
ignores it, since the AAR is multi-ABI and Gradle picks the right `.so` per
device. The destination differs by platform: `android-aar` writes a single
`.aar` file, while the three SDK kinds unpack into a prefix directory that
`find_package(migo)` reads. `apple-sdk` is one Swift package for iOS and macOS:
it unpacks to the package directory an Xcode project adds as a local package,
and in local mode links `platforms/apple` of the checkout once
`scripts/build-apple-sdk.sh` has assembled its engine.

## Android without Gradle (NDK / C ABI)

The `android-java/` example uses the Java/Kotlin SDK. To embed Migo from native
code instead, the same release publishes a C ABI package per ABI:

```bash
# Replace v0.9.22 with the tag you want -- see the releases page for what's current.
curl -fsSLO https://github.com/minigame-labs/migo-runtime/releases/download/v0.9.22/migo-0.9.22-capi-android-arm64.tar.gz
tar xzf migo-0.9.22-capi-android-arm64.tar.gz
```

Its `README.md` carries the two CMake flags an NDK consumer must pass; without
them the build fails with errors that point somewhere other than the cause.

## Contact

- Commercial licensing: licensing@minigame-labs.com
- Security reports: see [SECURITY.md](SECURITY.md)

## Licence

See [LICENSE](LICENSE).
