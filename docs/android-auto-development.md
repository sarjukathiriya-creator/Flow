# Flow Android Auto development

Baseline: fork main commit `495897bf383971d57aebab9ba70b59c38d518b92`, versionName 3.0.5, versionCode 20. This is the fork's main snapshot, not a verified release-tag checkout. compile SDK 37.1, target 36, min 26. GPLv3 retained.

## Phase 0 — baseline (CI pending)
- Fork access verified. Build uses `:app:testGithubDebugUnitTest :app:assembleGithubDebug` and uploads debug APKs. Debug application ID suffix `.debug` avoids replacing official Flow. Upstream release/nightly signing keys are not required. Fork workflow intentionally skips upstream release pipeline including lint/format/R8 checks; restore equivalent checks before production release. Debug signing may vary between runners. No automatic release publication.
- Graphify CLI unavailable in connector environment; no application code changes in this phase.
- Test on Samsung S24 Ultra / Ford Kuga while parked: mobile music home, Android Auto visibility, browse tabs, search/playback, artwork, queue. Record actual results; debug build visibility may depend on Android Auto development settings.

## Roadmap
1. Trace Media3 browse service and music home data sources; reproduce missing recommendations.
2. Reuse existing Speed Dial and Quick Picks data, playable IDs and shuffle.
3. Artists, daily mixes, repeat and rediscovery.
4. Artwork, library, playlists and queue parity.
5. Regression tests, performance and Ford validation.

Use feature branches and PRs, preserve mobile behavior, avoid duplicate network pipelines, respect Android Auto media templates. No video mirroring. Baseline build and device tests not yet verified.
