# dic-ci

Shared GitHub Actions workflows for Digital InnoCent Android apps.

## `android-play-release.yml`

Builds a signed AAB and uploads it to Google Play. App repos call it with their
package name and their own secrets, so the build logic lives in one place.

What it does:

1. Reads `version: x.y.z+build` from `pubspec.yaml`.
2. Asks Play for the highest `versionCode` already in use (when credentials are
   available) and bumps to `max(current, play) + 1`, so uploads never collide.
3. Commits the bump back to the branch (`[skip ci]`, skipped on dry runs).
4. Restores the upload keystore from `KEYSTORE_BASE64` and writes `key.properties`.
5. Runs `flutter build appbundle --release`.
6. Verifies the AAB is signed with the expected upload key certificate.
7. Uploads to the selected Play track with the selected status (and optional
   staged rollout + en-US release notes).
8. Uploads the AAB (and mapping file when present) as a workflow artifact.

### Usage

```yaml
jobs:
  release:
    uses: ahmedtohamy1/dic-ci/.github/workflows/android-play-release.yml@main
    with:
      package_name: com.diginnocent.example
      key_properties_path: android/key.properties
    secrets:
      PLAY_SERVICE_ACCOUNT_JSON: ${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}
      DIC_CORE_TOKEN: ${{ secrets.DIC_CORE_TOKEN }}
      KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
      KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
      KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
```

Inputs: `package_name`, `track`, `status` (`completed` / `draft` / `inProgress`),
`user_fraction`, `release_notes`, `bump_version`, `dry_run`, `flutter_version`,
`java_version`, `key_properties_path`, `keystore_store_file`.

### Required secrets (per app repo)

| Secret | What it is |
|---|---|
| `PLAY_SERVICE_ACCOUNT_JSON` | Google Play Developer API service account key (JSON) |
| `DIC_CORE_TOKEN` | Fine-grained PAT, contents: read, only on `dic-flutter-core` |
| `KEYSTORE_BASE64` | Upload keystore, base64 encoded |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Key password |
| `KEY_ALIAS` | Key alias (usually `upload`) |

### One-time Play API setup

1. In Google Cloud Console create (or pick) a project and enable the
   **Google Play Android Developer API**.
2. Create a service account in that project and download a JSON key.
3. In Play Console → **Users and permissions** → **API access**, link the Cloud
   project and invite the service account email, granting it at least
   *Release to testing tracks* (add *Release to production* when needed) for the
   four apps. Only an account admin can do this.
4. Put the JSON key in `PLAY_SERVICE_ACCOUNT_JSON` for each app repo.

### Notes

- `dry_run: true` builds and verifies the AAB without uploading or committing.
- `status: draft` uploads the bundle but leaves it needing a manual publish in
  Play Console; `status: completed` publishes to the chosen track immediately.
- Staged rollout: `status: inProgress` with `user_fraction: "0.1"` for 10%.
