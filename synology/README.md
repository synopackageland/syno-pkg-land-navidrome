# Navidrome for DSM


## 0.64.2-0022: installation reliability

Rebuilt with CLI 0.53.16. The ingress, gateway and Portal nginx reload is now
declared only for package start and stop: INFO keeps
`startstop_restart_services="nginx.service"` and no longer sets
`instuninst_restart_services`. The install-time reload could collide with DSM
`API.Info` and make Package Center show a `t.indexOf` error after installing.
SDK, App runtime, upstream version and image are unchanged.

## 0.64.2-0021

Temporary files use SDK disk scratch at `/tmp` (`TMPDIR=/tmp`; package UID,
mode 0700, emptied at every container start) instead of a 32 MiB memory tmpfs.
The startup adapter is still unpacked and executed from `/tmp`; the scratch
mount allows execution. This build uses SDK/App 0.53.25, CLI 0.52.16, templates
0.41.5 and executor v0.53.6. See [validation](docs/validation.md).

## 0.64.2-0020

Select an existing music folder at any depth inside a supported local ACL share.
The `/music` mount stays read-only, and private state stays in its named volume.
This candidate uses SDK/App 0.53.23, CLI 0.52.15 and templates 0.41.5.
See [folder selection](docs/folder-picker.md) and [validation](docs/validation.md)
for upgrade retention and the validation results.

## 0.64.2-0016

Use DSM's fixed HTTPS entry at `/synopkgland/SynoPkgNavidrome/` with
CLI 0.47.1, Go SDK 0.46.1, executor 0.39.0 and templates 0.38.0. The dedicated public gateway
port and its installer option are removed. The official image and application
code remain unchanged. Header sign-in, Application Privilege, read-only music
access and native authentication for `/rest` and `/share` are retained.

The wrapper configures native `ND_BASEURL` and uses that namespace for account
bootstrap, browser account policy and logout. The private `/ping` health check
and signed account-deletion control remain on their existing private endpoints.
Existing music and data volumes are retained during an in-place upgrade.


## 0.64.2-0012

Rebuilt with CLI 0.42.2, SDK/App/executor 0.42.0 and templates 0.37.0.
The upstream 0.64.2 image, application code and entry policy are unchanged.
There is no custom UI kit dependency to update. The npm lockfile uses only
registry.npmjs.org. Check, x86_64 build, inspect and the packaged adapter
boundary verification pass. This rebuild does not publish a release.
An in-place upgrade retained saved settings, the gateway port and music/data
mounts. Administrator opening from the DSM menu reaches the native Navidrome
Songs navigation through the existing identity gateway at `/app/`. This Compose
package does not declare `daemon.ingress`; its entry is not a daemon path.

## 0.64.2-0011

NAS upgrade and the CLI 0.41.9 app-open smoke are verified: administrator,
permitted normal user and signed-out entry all pass, including self-signed
DSM and gateway certificates. The App's entry policy and smoke are unchanged.

Repackaged with SDK/App 0.38.2, CLI 0.41.9, templates 0.35.5 and executor
v0.38.2. The upstream image and UI are unchanged; this package has no custom SDK
UI kit frontend (`toolchain.json` records `ui: null`). Installation defaults to the
dedicated `Navidrome` music share with read-only package access, and offers the
gateway HTTPS port (default 28543). Upgrades retain saved ports and music-folder
selections. Shared music is retained on uninstall. Approval retention is unknown
without a comparable installed baseline; review the SDK approval screen.
If a retained legacy music share lacks package-account read access, choose the
dedicated `Navidrome` share in the upgrade wizard.

The minimal app-open smoke checks administrator, permitted normal-user and
signed-out entry using Navidrome's native Songs navigation. The existing music,
playback, sharing and denial acceptance suite remains available separately.

## 0.64.2-0010: SDK entry-gate migration

Built with SDK/App/templates 0.32.0, CLI 0.34.0 and executor v0.32.0.
Only `/rest`, `/share` use upstream authentication; all other browser paths retain the DSM entry gate.
Protected executor payloads changed: administrator approval is required again after upgrading.
No NAS installation or device acceptance was performed for this rebuild.

## 0.64.2-0007

Improve opening the App from the DSM menu and external access settings. Built with SDK/App 0.30.2 and CLI/templates 0.30.0. No NAS testing was performed for this toolchain rebuild.

改善從 DSM 選單開啟 App 與外網存取設定；使用 SDK/App 0.30.2 和 CLI/templates 0.30.0 重建

Official Navidrome image and UI with DSM account sign-in, a read-only music
share, native Subsonic authentication and anonymous public share links.
See [the integration design](docs/design.md) for identity, isolation, account
retention and uninstall boundaries.

Requirements: DSM 7.2.1 or later, x86_64, Container Manager and a browser-trusted
DSM system default HTTPS certificate.
Device acceptance is tracked separately; building an SPK does not certify a NAS.

## Build

Use the published pins in `toolchain.json`. Configure a disposable Linux Docker
builder with Node 24, Python 3, Go 1.26.10 and normal registry access. Mount the
repository at `/work`, then run `sh synology/scripts/build-linux.sh`. Optional
`SYNOPKGLAND_COMPOSE_REGISTRY_MIRRORS` changes registry metadata transport only.
No source override is supported. The image lock contains the immutable official
image; no image is rebuilt. Generated Compose contains the compiled adapter and
is a build artifact. The same native binary is included as the SDK deletion hook.

Artifacts are in `synology/dist`; `synology/evidence` contains check/build/inspect
results. See [focused verification](tests/README.md) for runtime and browser
acceptance. Keep device-specific evidence outside this public repository.

To update: run `bash synology/upgrade.sh vX.Y.Z N` with an explicit release tag
and build number. An upstream version change resets the build to 1; an upgrade
within the same upstream version requires a larger build. The script requires
a clean tracked worktree and checks upstream files against the recorded baseline.
The Synology packaging directory and its dedicated CI workflow are fork-owned.

## Use

Install the SPK and accept the dedicated `Navidrome` share,
and grant the App privilege to the intended DSM accounts. DSM creates the share
and grants the package read-only access. The wizard validates an optional existing folder for supported local storage;
DSM grants read-only package-account access without a prior grant.
Open Navidrome from the DSM main menu. Each DSM user gets an upstream account;
DSM administrators get Navidrome administration. The first ordinary login does
not gain administration. The upstream UI scans and plays the selected library.

Set a separate **Navidrome password** in personal settings before configuring a
Subsonic client. Use this App's HTTPS URL, the displayed Navidrome username and
that password. The Subsonic server URL includes `/synopkgland/SynoPkgNavidrome`.
Never enter the DSM password in the Subsonic client. `/rest`
requires Navidrome credentials even when the browser has a DSM session. A
published `/synopkgland/SynoPkgNavidrome/share/` link opens anonymously; remove the share to revoke it.

Named data volumes survive both uninstall choices. The uninstall
message reports this explicitly; delete-data does not delete those volumes.

## App-open smoke

Install Chromium once with `npx --no @e2e-dev/web install chromium`. Set
`DSM_E2E_SSH` to the NAS SSH destination and `DSM_E2E_ACCOUNT_ADMIN` and
`DSM_E2E_ACCOUNT_NORMAL` to private mode-600 account files accepted by the CLI.
The normal account must already have this App's Application Privilege. Run
`npm run e2e:smoke`; all A/N/X scenarios must pass (an omitted normal account
causes N to skip). The command uses `e2e.smoke.config.ts` and the CLI tunnel
helper, which forwards a free local loopback port to DSM port 5000 and sets
`DSM_E2E_URL` to its HTTP URL. Run the tunnel on the Linux test host and close it
after testing. Ensure the browser can reach DSM HTTPS and its authorization callback; the
App uses the fixed path on the same DSM origin. The CLI helper accepts self-signed
DSM and gateway certificates without App-specific certificate settings.
Keep accounts, profiles and device evidence outside version control.

## Official package icon

The DSM package uses the official project artwork, preserved unchanged and only resized/rasterized to the required icon sizes. See [assets/icon-source.json](assets/icon-source.json) for the source revision and original SHA-256, and [NOTICE](NOTICE) for attribution and the applicable image license. The package ID remains `SynoPkgNavidrome` for upgrade continuity.

See [the 0.65.0 rebuild record](wizard-share-rebuild.json) for release checks
and device acceptance status.
