# BDI Dictate

BDI Play Designs' build of [Handy](https://github.com/cjpais/Handy) (MIT, by CJ Pais): push-to-talk
dictation for Mac and Windows that transcribes on the computer itself.

## What we changed from Handy

- **Name and identity:** the app is "BDI Dictate", bundle id `com.bdiplaydesigns.dictate`, so it
  installs beside upstream Handy and keeps its own settings and permissions.
- **Hotkey:** hold **fn** on the Mac, hold **Right Ctrl** on Windows (Windows can't see fn).
  Hold to dictate, release to paste; a quick tap keeps it recording until the next tap.
  Change it any time in Settings.
- **Local only:** the cloud AI post-processing providers (OpenAI, Anthropic, OpenRouter, Groq,
  Cerebras, Z.AI, AWS Bedrock) are removed. Post-processing can only use Apple Intelligence (on
  the Mac) or a server on this computer or the local network / Tailscale
  (`src-tauri/src/llm_client.rs`, `is_local_network`). Anything else is refused.
- **No update checks:** the updater plugin is off, so the app never offers upstream Handy's
  releases. New versions come from this repo's Releases page.
- **Security clean-up (2026-12-16):**
  - The upstream "transcription hook" is removed (any executable placed in the app data folder
    was run on, and could read or rewrite, every dictation).
  - The "external script" paste method is refused on Mac and Windows (it ran a configurable
    program with each dictation's text).
  - The webview can no longer read any file on disk: the asset protocol is limited to the
    recordings folder, and a Content Security Policy blocks remote scripts, frames and
    connections.
  - Nix packaging, the upstream RPM signing key, funding and issue templates are removed.
- **No telemetry:** Handy has none. The only other network use is downloading a speech model
  you pick (from Handy's model host, `blob.handy.computer`).

Recommended models: **Parakeet V3** (fast, English and European languages) or **Whisper Large
v3 Turbo**. Both use about 1-2 GB of RAM while loaded.

## Making a release

1. Bump `version` in `src-tauri/tauri.conf.json` (and `package.json`, `src-tauri/Cargo.toml`).
2. GitHub → **Actions** → **Release** → **Run workflow** on `main`.
3. About 30-40 minutes later the release appears under **Releases** with:
   - `bdi-dictate_<ver>_aarch64.dmg` — Apple Silicon Macs, unsigned (first open: System Settings → Privacy & Security → Open Anyway)
   - `bdi-dictate_<ver>_x64.dmg` — Intel Macs, unsigned (first open: System Settings → Privacy & Security → Open Anyway)
   - `bdi-dictate_<ver>_x64-setup.exe` — Windows, unsigned (SmartScreen: More info → Run anyway)

## Mac signing secrets (optional, not set up)

The builds are unsigned on purpose (internal use, Brendon 2026-12-16). To sign and notarize the Mac
builds later, set `sign-binaries` in `.github/workflows/release.yml` back to
`${{ contains(matrix.platform, 'macos') }}` and add these secrets.

Repo → Settings → Secrets and variables → Actions → New repository secret:

| Secret                       | What it is                                                                                                                              |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `APPLE_CERTIFICATE`          | The **Developer ID Application** certificate exported from Keychain Access as a `.p12`, then base64'd (`base64 -i cert.p12 \| pbcopy`). |
| `APPLE_CERTIFICATE_PASSWORD` | The password you set when exporting the `.p12`.                                                                                         |
| `KEYCHAIN_PASSWORD`          | Any random string (used for a throwaway keychain on the build machine).                                                                 |
| `APPLE_ID`                   | The Apple ID email on the BDI Play Designs developer account.                                                                           |
| `APPLE_PASSWORD`             | An **app-specific password** for that Apple ID (account.apple.com → Sign-In and Security → App-Specific Passwords).                     |
| `APPLE_TEAM_ID`              | The 10-character Team ID (developer.apple.com → Account → Membership details).                                                          |

Without them the Mac build still runs but comes out unsigned.

## Pulling in upstream fixes

`git remote add upstream https://github.com/cjpais/Handy && git fetch upstream && git merge upstream/main`,
then re-check the changes listed above (settings defaults, `llm_client.rs`, `tauri.conf.json`,
`Footer.tsx`, `.github/workflows/release.yml`).
