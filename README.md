# Sparkly question content

- `questions/questions-vX.Y.Z.json`: one question pack per version. Never edit a published pack; add a new version instead.
- `manifest.json`: points the app at the current pack.

This repository must stay public: the app downloads from `raw.githubusercontent.com` without signing in.

Manifest URL:
`https://raw.githubusercontent.com/Qyentra-Labs/sparkly_data/main/manifest.json`

## Publishing new questions

1. In the Sparkly project, edit `assets/content/decks.json` and raise its `contentVersion`. Keep the IDs of existing questions: saved questions and progress depend on them.
2. There, run `dart run tool/publish_content.dart ../../QyentraLabsConfig/sparkly-content`. It checks the questions, adds the pack here and updates `manifest.json`.
3. Raise `minimumAppVersionCode` in `manifest.json` only if the questions need a newer app.
4. Commit and push, then open the manifest URL in a browser and check that it shows the new version. GitHub can take a few minutes.
5. In Firebase Remote Config, set `questions.contentVersion` in `app_config` to `X.Y.Z` and publish.

Do step 5 last. The app downloads only when that version is higher than its own and equals the manifest's version. New questions appear the next time the app is opened after the download.
