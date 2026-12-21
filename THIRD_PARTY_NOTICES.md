# Third-party software and assets

SoulSound's original source code is distinct from third-party dependencies and assets. Any project license applies only to material the project has the right to license; third-party material retains its applicable terms.

The Gradle configuration declares AndroidX, Kotlin and kotlinx.coroutines, Firebase, Retrofit, OkHttp, Moshi, and testing libraries including JUnit and Robolectric. This is a preliminary inventory, not a complete license audit. Exact artifact licenses, transitive dependencies, required notices, and bundled audio, images and fonts must be checked before release.

Firebase services are subject to their own service terms. Contributors must not commit private credentials, signing keys or proprietary assets without authorization.

No runtime testing or full dependency resolution has been performed as part of this documentation review.

## Review evidence — 2026-12-21

Upstream repository license metadata identifies AndroidX, kotlinx.coroutines, Firebase Android SDK and Moshi as Apache-2.0, and JUnit 4 as EPL-1.0. Robolectric's upstream LICENSE begins with MIT terms; additional notices and exact release terms remain to be checked. Retrofit and OkHttp upstream lookups redirected or failed; exact release licenses remain unverified. These are upstream observations, not a resolved artifact audit.

The complete main-branch tracked-file inventory contains no standalone audio or font files. The audio engine synthesizes PCM using AudioTrack and also supports MediaPlayer playback; external media rights remain unverified. Typography uses FontFamily.Default. Launcher icon WebP/XML files are present; the maintainer confirms these are original AI-assisted assets created for SoulSound. This is a maintainer declaration, not independent provenance verification.

Before release, resolve the Gradle dependency graph, check artifact-level licenses and notices, and review rights for any newly added assets or external media. Do not treat this preliminary review as a release clearance.

## Maintainer clarification

The maintainer confirms that external audio content is not currently populated; playback support is planned for future content. Future uploads require their own rights review before distribution. This does not constitute a claim of rights over future media.
