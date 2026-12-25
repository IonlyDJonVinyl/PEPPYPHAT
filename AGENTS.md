# AGENTS.md: the public PEPPYPHAT build and download repo

Read all of this before you touch this repo. It is short on purpose. Follow it exactly.

## What this repo is, and what it is not
- `IonlyDJonVinyl/PEPPYPHAT` (this repo, **public**) holds only: this guide, the build workflow(s), README, LICENSE, notices, pictures, and the **releases** (the downloads) of PEPPYPHAT.
- The source code lives in the **private** repo `IonlyDJonVinyl/peppy-plugins-source`, folder `peppyphat/`. All code work happens there, never here. Locally: `D:\PEPPY_PLUGINS\release-source\peppyphat` (that repo is shared with the Essentials; another session may be working there, so touch only this folder).
- This repo is public only because GitHub runs Mac builds for free in public repos. The owner does not pay for Mac builds. Never suggest paying, never move builds to a private repo.

## Things that must never break
1. **The repo name and visibility.** The plug-in's built-in updater, the PEPPY website (peppymakesmusic.com) and older download links read `github.com/IonlyDJonVinyl/PEPPYPHAT/releases`. Never rename this repo, never make it private, never delete or edit existing releases, tags or their assets.
2. **Asset names.** Releases use tag `v<version>` and exactly these files: `PEPPYPHAT-v<version>-Windows-x64.zip`, `PEPPYPHAT-v<version>-macOS-Universal.zip`, and a `.sha256` next to each. The updater and the site depend on these names. Do not rename them.
3. **No source here, ever.** Do not copy, commit or upload any file of the private repo into this repo: not as a file, artifact, log line or release asset. Only finished zips (and their checksums) leave a build.
4. **The secret.** `SOURCE_KEY` is a read-only deploy key for `peppy-plugins-source`. Never print it, never `echo` secrets, and never add triggers that run with secrets on other people's code (no `pull_request`, no `pull_request_target`, no `push`). Workflows here stay `workflow_dispatch` only.
5. Never force-push here and never rewrite this repo's history.

## How to build and release
The Mac build runs here; the Windows zip is built on the owner's PC, as before.
1. In `peppy-plugins-source` (folder `peppyphat/`): finish the work, raise the version in its `CMakeLists.txt`, test on Windows, commit (add `[skip ci]`) and push. Note the branch you pushed (`git -C D:\PEPPY_PLUGINS\release-source branch --show-current`).
2. Mac build, nothing published: `gh workflow run macos.yml -R IonlyDJonVinyl/PEPPYPHAT -f ref=<that branch>`, then `gh run watch <run id> -R IonlyDJonVinyl/PEPPYPHAT` and `gh run download <run id> -R IonlyDJonVinyl/PEPPYPHAT -D <empty folder>`.
3. Make the Windows zip locally with the same naming and a `.sha256` file next to it (`sha256sum <zip> > <zip>.sha256`).
4. Only after the owner says yes to publishing: `gh release create vx.y.z <the two zips and two .sha256 files> -R IonlyDJonVinyl/PEPPYPHAT --target main --title "PEPPYPHAT vx.y.z" --notes "<short notes>"`. Never overwrite an existing release.

## If a build fails
- Read the log: `gh run view <run id> -R IonlyDJonVinyl/PEPPYPHAT --log-failed`.
- Fix the cause in the private repo, push it there, and build again. Do not weaken tests and do not edit the workflow to skip steps.
- "Permission denied (publickey)" or "repository not found" at "Get private source" means the deploy key is missing or was removed. Tell the owner; do not create tokens or keys without their yes.

## Changing this repo itself
Only the workflows, this guide and the README should ever change. Keep each commit small, explain it, and end the commit message with the attribution line your instructions give.

## The other PEPPY plug-ins
All follow this pattern: a public repo under the name the updater uses (only builds and releases) plus private source.
OTTer -> OTTer-source; Onyx -> Onyx-source; TapeStop9000 -> TapeStop9000-source;
PEPPY-Essentials, PEPPYPHAT, PEPPY-Parametric-EQ-2, PEPPY-Red-Overdrive -> peppy-plugins-source (one private repo, one folder each).
Each public repo has its own AGENTS.md; read that one, do not assume.
