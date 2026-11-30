# SIMBA Sender — downloads

Baixe o programa em **https://faamk.github.io/simba-sender/**.

Este repositório só guarda as versões prontas (aba *Releases*) e a página de download.
O código-fonte fica em um repositório privado.

---

## For maintainers

How it works:

1. A push to `main` in the private repo `Faamk/R3-Sof` runs `.github/workflows/request-build.yml`
   there, which sends a `repository_dispatch` (`source-push`) here.
2. `.github/workflows/build.yml` waits 30 minutes. Another push during the wait cancels it and
   starts a new wait, so a burst of commits makes one build.
3. On `windows-latest`: checks out R3-Sof, writes the OAuth client from a secret, runs
   `build.ps1` (tests + PyInstaller), publishes a Release with `SIMBA-Sender.exe` (keeps the
   newest 10) and deploys `R3-Sof/site/` to Pages.

Build right away: **Actions → Build SIMBA Sender → Run workflow** (skip wait is on by default).

The source of truth for this folder is `R3-Sof/release/downloads-repo/`.

### One-time setup

1. Create a **fine-grained personal access token** (GitHub → Settings → Developer settings →
   Fine-grained tokens), resource owner `Faamk`, repositories `R3-Sof` and `simba-sender`,
   permission **Contents: Read and write**. Copy it.
2. Store it in both repos:
   ```powershell
   gh secret set DOWNLOADS_REPO_TOKEN --repo Faamk/R3-Sof
   gh secret set SOURCE_REPO_TOKEN --repo Faamk/simba-sender
   ```
   (each command asks you to paste the token)
3. Google sign-in: once the OAuth "Desktop app" client exists (see R3-Sof README, *Sign in with
   Google*), store its JSON here:
   ```powershell
   Get-Content M:\R3-Sof\credentials\google-oauth-client.json -Raw | gh secret set GOOGLE_OAUTH_CLIENT_JSON --repo Faamk/simba-sender
   ```
   Builds made before this step open fine but cannot sign in to Google.
4. **Settings → Pages → Source: GitHub Actions.**

Never put `service-account.json` in a secret here or in a release.
