# dic-ci

Shared GitHub Actions workflows for Digital InnoCent Android apps.

## `android-play-release.yml`

Builds a signed AAB and uploads it to Google Play. It is called from the app repos;
each app supplies its package name and its own secrets.

```yaml
jobs:
  release:
    uses: ahmedtohamy1/dic-ci/.github/workflows/android-play-release.yml@main
    with:
      package_name: com.diginnocent.example
      key_properties_path: android/key.properties
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
      KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
```

Inputs: `track`, `status` (completed/draft/inProgress), `user_fraction`,
`release_notes`, `bump_version`, `dry_run`, plus Flutter/Java versions and the
`key.properties` location.