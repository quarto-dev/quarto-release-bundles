# quarto-release-bundles

Packaging repo for Quarto products on Windows package managers. No application code: package metadata, PowerShell updaters and GitHub Actions workflows. Currently the Chocolatey package for `quarto-dev/quarto-cli`.

`README.md` covers the other channels (winget, Scoop, conda, PyPI); they live in other repos.

## Layout

- `chocolatey/quarto.nuspec`: package metadata; `<version>` and `<releaseNotes>` are rewritten by the updater.
- `chocolatey/update.ps1`: finds the latest stable release, updates the nuspec and `legal/VERIFICATION.txt`, downloads the Windows zip into `tools/`, runs `choco pack`.
- `chocolatey/tools/chocolateyinstall.ps1`: unzips the embedded bundle and adds `.ignore` files.
- `chocolatey/legal/`: license and `VERIFICATION.txt` (bundle URL and SHA256).
- `.github/workflows/`: `workflow_dispatch` only; nothing runs on a schedule or push.

The zip in `tools/` and the `.nupkg` are gitignored build outputs. Packages are full offline bundles: the zip is embedded, nothing is downloaded at install time.

## Release flow

1. Chris dispatches the workflow. Input `publish` defaults to `false`.
2. The updater reads the latest stable version, and if it is newer than the nuspec `<version>`, rewrites nuspec and `VERIFICATION.txt`. It downloads and packs either way.
3. The workflow test-installs the package from the local folder, then uninstalls it.
4. If the version changed, `github-actions[bot]` commits `New <product> version X.Y.Z` to `main`.
5. If `publish` is true: `choco apikey` then `choco push` to `https://push.chocolatey.org/` with the `CHOCO_KEY` secret.

Version source: `https://quarto.org/docs/download/_download.json`.

## Rules for agents

- Never dispatch with `publish: true` or run `choco push` without Chris's explicit go-ahead in that turn. A community-repo push cannot be unpublished.
- Running an updater locally edits tracked files and downloads the full bundle. Do it on a branch and review `git diff` afterwards.
- Prefer source (`chocolatey/choco`, the product repo's workflows and releases) over DeepWiki: its index can be months stale. Check its "Last indexed" date.

## Chocolatey rules

- Embedding binaries in a community-repo package requires `VERIFICATION.txt` and a license file, even for the software vendor (validator rules CPMR0005, CPMR0006, CPMR0060). Accepted names: `VERIFICATION`, `VERIFICATION.md`, `LICENSE`, `LICENSE.md`, `LICENSE.txt`, `NOTICE*`; casing is ignored. `VERIFICATION.txt` tells a moderator how to verify the files against the official source: URL and checksum.
- Community-repo packages are limited to 150 MB (CPMR0028). Check the nupkg size before publishing; the quarto bundle is close to the limit.
- Shims: after install, Chocolatey shims every `*.exe` found recursively in the package folder (`ShimGenerationService.cs`). An empty `<name>.exe.ignore` next to an exe suppresses its shim; `<name>.exe.gui` marks a GUI app. A bundle with several executables needs `.ignore` files for all but the one that belongs on PATH.
- Ids: lowercase, hyphens not dots, no `chocolatey` in the id. Prerelease goes in `<version>` (`1.0.0-beta`; SemVer 2.0 such as `1.0.1-alpha.23` is allowed since choco 2.0), never in `<id>` (CPMR0024). Installing a prerelease needs `--pre`.
- Moderation: a community-repo push is held until automated validation and verification pass and a moderator approves, unless the package is trusted. A maintainer cannot moderate their own package.
- Push: `choco push [file.nupkg] --source https://push.chocolatey.org/` needs an API key saved with `choco apikey add -k <key> -s https://push.chocolatey.org/` or passed with `--api-key`. With several `.nupkg` in a folder, give the path.
