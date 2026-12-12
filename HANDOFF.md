# HANDOFF: SuperTuxKart PS4 v0.11.0 documentation and release

**Internal handoff. Do not publish this file, link it from the README, or paste it into the GitHub release body.**

**Your job:** act as the senior technical writer and release engineer for the final v0.11.0 documentation and the actual GitHub release. Rewrite the public README so it is detailed, accurate, candid, and free of filler. Then publish the existing, already-built package as the v0.11.0 GitHub Release. Do **not** rebuild the package. Do **not** change game code. Do **not** treat the current README or release notes as sacred; improve them where needed, but preserve every tested fact and caveat below.

The user rejected the previous 385-line handoff as far too short. This document is deliberately exhaustive. Use it as the source of truth, then inspect the repository files named below before writing. If this file and an older document disagree, this file and the actual package/code state win. Do not silently drop caveats to make the project sound more finished than it is.

---

## 0. State at a glance

- GitHub repository: `https://github.com/shitastical/supertuxkart-ps4`
- Default branch: `main`
- Release version: `v0.11.0`
- Package content version: `00.11`
- Release commit: `6f02f58d4fcda4521dc2bd50073f778e3054d855` (`Release v0.11.0`)
- `main`: `6f02f58d4fcda4521dc2bd50073f778e3054d855`
- `ps4-work`: `6f02f58d4fcda4521dc2bd50073f778e3054d855`
- Annotated tag object: `b62b054a8585c86a4d3ee9e676b5b51097063218`
- `v0.11.0` tag target: `6f02f58d4fcda4521dc2bd50073f778e3054d855`
- Branches and tag were already pushed to the `github` remote before release work was stopped.
- **There is no GitHub Release object yet. `gh release view v0.11.0` returns “release not found.” No package or checksum is attached to GitHub.**
- Exact package: `/home/leo/Desktop/SuperTuxKart PS4/stk-code/out/SuperTuxKart-PS4-v0.11.0.pkg`
- Package size: `1,161,756,672` bytes
- Package SHA-256: `953676340072d488bf1b99b6ad7d8c02ed1dc20844f1d1bf6c899a74905c827c`
- Checksum file: `/home/leo/Desktop/SuperTuxKart PS4/stk-code/out/SuperTuxKart-PS4-v0.11.0.pkg.sha256` (95 bytes, verifies OK).
- Test console: PS4 slim, firmware `13.52`. It is the only console/firmware combination tested.
- `v0.10.0` is withdrawn. It used a developer data layout and is not a usable public release.
- Current repository status: clean except untracked `HANDOFF.md` (verify before committing).
- The release is authorized. Once docs are final and the exact assets are uploaded and verified, publish. Do not stop at a draft unless there is a real blocker; if blocked, leave a clear draft and report what is missing.

The previous assistant was told explicitly not to make the release. You are the next model, and the user wants you to write the final detailed README and perform the actual release. Do not hand back another plan.

---

## 1. User requirements and writing brief

The user wants:

1. A handoff detailed enough for a model with no conversation history.
2. A final README that is **very detailed but not full of filler**.
3. Every tested/working feature listed accurately.
4. Every important caveat, especially:
   - changing controls settings is untested;
   - changing graphics settings is untested.
5. Both add-on install paths explained:
   - in-game curated Add-ons menu;
   - manual drag-and-drop/copying of a mod.
6. The exact tested package preserved. Do not rebuild it.
7. The real GitHub release published by you, not another planning document.

A previous 393-line README exists. Length alone is not the goal, but the user does not want a thin summary. A 450–650 line README is reasonable if every section carries real information. Remove repetition and marketing language, but keep exact commands, compatibility limits, and honest test status.

Write like an engineer documenting a real port: concrete, specific, willing to state limitations. No fake enthusiasm, no “seamless,” no claims that the port is more finished than the test matrix supports. The user is direct; do not pad the README with generic SuperTuxKart history.

---

## 2. Git and GitHub state

### 2.1 Remotes and repository

- Release repository: `shitastical/supertuxkart-ps4`, public.
- Default branch: `main`.
- `github` remote is the release destination.
- `origin` is upstream SuperTuxKart (`supertuxkart/stk-code`). **Never push to `origin`.**
- Local release checkout used here: `/home/leo/stk-ps4-github`.
- GitHub CLI is authenticated as the repository owner. Do not print or request tokens.

Expected remote layout:

```text
github  https://github.com/shitastical/supertuxkart-ps4.git
origin  https://github.com/supertuxkart/stk-code.git
```

### 2.2 Current commits and tag

At the time of writing:

```text
main      6f02f58d4fcda4521dc2bd50073f778e3054d855  Release v0.11.0
ps4-work  6f02f58d4fcda4521dc2bd50073f778e3054d855  Release v0.11.0
v0.11.0   annotated tag object b62b054a8585c86a4d3ee9e676b5b51097063218
          target 6f02f58d4fcda4521dc2bd50073f778e3054d855
```

The tag and both branches are already public. The tag does not imply a GitHub Release exists. Do not assume a fresh repository state.

The code is based on upstream STK checkout:

```text
b2a9f223326422aa2dd4eea28319b0c5115fde03  Minor physics cleanup
```

### 2.3 Tag decision

Because the tag has already been pushed, do not casually rewrite it.

If you only change Markdown docs after `6f02f58`, you have two choices:

- **Recommended:** leave `v0.11.0` at `6f02f58`, commit the final README to `main`, and use the improved README/release notes for the release page. The package still matches the tagged code.
- **Only if the user explicitly requires the tag to contain the final README:** create a documentation-only commit, verify there are no non-Markdown code changes, then move the annotated tag **before creating any GitHub Release object**. Use force-with-lease, never a blind force push.

Do **not** move the tag after publication. Do not create a second tag such as `v0.11.0-final`; that would create two competing releases for the same package. Do not force-push `main`.

Before moving a tag, confirm no release exists:

```bash
gh release view v0.11.0
# Expected: release not found
```

Then, for a docs-only commit:

```bash
# Must be empty: no code/build changes since the tested commit.
git diff --stat 6f02f58..HEAD -- . ':(exclude)*.md'

git tag -f -a v0.11.0 -m "SuperTuxKart PS4 v0.11.0" HEAD
git push github refs/tags/v0.11.0 \
  --force-with-lease=refs/tags/v0.11.0:b62b054a8585c86a4d3ee9e676b5b51097063218
```

If the lease check fails, stop. It means the remote tag changed.

### 2.4 What is not done

- No GitHub Release object.
- No release assets.
- No checksum on the release page.
- The current README release link will 404 until you create it.
- The current release notes describe v0.11.0 as released, but that is prospective documentation, not proof of publication.
- No post-release verification.
- `HANDOFF.md` is untracked and should stay internal unless the user asks otherwise.

Re-check live state before release. Do not rely only on this snapshot.

---

## 3. Exact release artifact

### 3.1 Package identity

```text
Filename: SuperTuxKart-PS4-v0.11.0.pkg
Bytes:    1,161,756,672
SHA-256:  953676340072d488bf1b99b6ad7d8c02ed1dc20844f1d1bf6c899a74905c827c
```

The package has an internal content-ID filename/hardlink:

```text
IV0000-STKR00001_00-STKPORT000000000.pkg
```

Both names point to inode `24654799`, with identical bytes and size. Upload the friendly name only. Do not upload the same 1.16 GB file twice.

Metadata:

- Title ID: `STKR00001`
- Content ID: `IV0000-STKR00001_00-STKPORT000000000`
- Display title: `SuperTuxKart`
- Package build version: `00.11` (public label `v0.11.0`)
- Target: PS4
- Standalone package containing `/app0/data`
- No external asset upload or FTP server required on the player's console

### 3.2 Checksum file and local verification

```bash
cd "/home/leo/Desktop/SuperTuxKart PS4/stk-code/out"
sha256sum -c SuperTuxKart-PS4-v0.11.0.pkg.sha256
stat -c '%s %n' SuperTuxKart-PS4-v0.11.0.pkg
sha256sum SuperTuxKart-PS4-v0.11.0.pkg
```

Expected:

```text
SuperTuxKart-PS4-v0.11.0.pkg: OK
1161756672 SuperTuxKart-PS4-v0.11.0.pkg
953676340072d488bf1b99b6ad7d8c02ed1dc20844f1d1bf6c899a74905c827c  SuperTuxKart-PS4-v0.11.0.pkg
```

If any value differs, stop. Do not publish.

### 3.3 Obsolete artifacts: do not upload

The `out` directory contains older files:

- `app.pkg.backup` — old package backup, `1,160,773,632` bytes. Not the release.
- `SuperTuxKart-PS4-v0.11.0-optionsfix.pkg` — early small package, `60,882,944` bytes. Not the release.
- Any package whose SHA-256 is not `953676340072d488bf1b99b6ad7d8c02ed1dc20844f1d1bf6c899a74905c827c`.
- `v0.10.0` artifacts. Withdrawn.
- The content-ID hardlink as a second asset.

### 3.4 Do not rebuild

The package is built, checksummed, and copied to the test console. Rebuilding can change bytes, timestamps, package metadata, or link order. A rebuilt file is a different artifact and cannot be represented as the tested v0.11.0 package without re-testing.

Docs-only edits do not require a rebuild. Do not run `ps4/build.sh` or `ps4/pkg.sh` for this release unless the user explicitly asks for a new build and accepts a new hash. If you accidentally rebuild, do not publish it; use the known artifact and report what happened.

---

## 4. Hardware test truth

### 4.1 Environment

- PS4 slim
- Firmware `13.52`
- 1920x1080 VideoOut path
- DualShock 4 controllers
- Two local users signed in for split-screen
- Game data/saves on `/data/stk`
- Installed via PS4 XMB package installer

Not tested:

- PS4 Pro, PS4 original, PS5/PS5 Pro
- Any firmware other than `13.52`
- Devkit/testkit
- External HDD installs
- Remote Play
- Suspend/resume or rest mode
- HDR, 4K, other resolutions/refresh rates
- 3–4 player split-screen
- Keyboard/mouse
- Wheels, flight sticks, third-party controllers

The README may say “tested on a PS4 slim running firmware 13.52.” It must not imply “works on PS4” broadly.

### 4.2 Verified working

- Standalone package installs through the PS4 package installer.
- Installed game launches from the home screen/XMB.
- Main menu renders and is navigable.
- Tutorial loads and is playable.
- Local races load and run.
- Two-player local split-screen works with two signed-in users and two DualShock 4s.
- Both controllers work for split-screen.
- Analog steering/acceleration work.
- Face/shoulder buttons, sticks, and menu navigation work in tested paths.
- Audio output works.
- In-game curated Add-ons menu can reach the catalogue, download an add-on, install it, and launch it. Tested with an Among Us kart, including racing with it.
- Manual add-on import works for the tested Mario Kart kart ZIP `mariokart_06315.zip`: imported, appeared in game, raced.
- Profiles, settings, and saves persist in `/data/stk` across launches.
- No separate asset upload or developer data directory is needed.
- PS4 input fixes, prompt/font path, and shader cache are present in the package.
- Earlier music slowdown/crackle was addressed; audio worked in tested paths.

Do not turn this into “all modes/tracks/karts/add-ons work.”

### 4.3 Implemented but not independently verified for the final package

- Track add-on import: importer accepts `track.xml` and routes under `tracks/`; no recorded hardware test of a dropped track ZIP.
- Battle/CTF arena import: `track.xml` with `arena="Y"`; no recorded hardware test.
- Soccer field import: `track.xml` with `soccer="Y"`; no recorded hardware test.
- Local add-on date repair / 1970 fix: code repairs zero/missing dates from folder mtime. Expected display around `21/11/2026` for the tested Mario entry, but no screenshot/log confirmation. Do not claim dates now display correctly as verified.
- PS4 IME/text entry: code pauses pads while IME is open; not verified in the final matrix.
- Final close/shutdown path: exists; repeatable final-package test not recorded.
- 3–4 player split-screen: four pad slots in code; only two players tested.
- Same-name manual mod replacement/rollback: staged replace exists; not independently exercised on hardware.
- Root-XML ZIP fallback: archive-name-derived install directory exists; only the tested Mario ZIP is confirmed.
- Unpacked-folder import: code supports it; recorded positive test used a ZIP.
- USB add-on scanning: code scans mounted USB roots; recorded positive test used internal path.
- IME edge cases, unusual display modes, suspend/resume, long-session stability.

Use “implemented,” “accepted by the importer,” or “not independently verified on hardware.” Do not move these into “Verified working.”

### 4.4 Explicitly untested/unsupported claims

Do not claim:

- Online or LAN multiplayer works.
- Changing control settings works.
- Remapping controls works.
- Changing graphics settings works.
- Selecting another resolution/refresh rate/visual preset works.
- Stable 60 fps or any benchmark.
- Works on every PS4 model/firmware.
- Every STK mode/track/arena/kart/challenge works.
- Every catalogue or third-party add-on works.
- Missing-asset mods look correct.
- Sony approval/licensing/official status.
- Formal package-signature audit/certification.
- Save migration from every prior build.
- Suspend/resume, Remote Play, HDR, 4K, high-refresh output.
- The exact final package was freshly reinstalled and every feature retested after the last docs commit.

Controls and graphics settings deserve their own explicit caveat because users will try them. The screens may open; that is not proof applying/persisting changes is safe. Say “untested and not part of the verified configuration; leave defaults.” Do not say “broken” unless established.

### 4.5 Performance

No frame-rate benchmark. Do not publish “60 fps,” “smooth,” “locked,” or “performance is great.” The port uses a RADV shader/pipeline cache at `/data/stk/cache`; earlier builds recompiled every launch and stalled. First launch after install may compile shaders; later launches reuse the cache. That is an implementation explanation, not a benchmark.

Internal port notes mention a fixed-pipeline warning and heap arena cap. Do not turn those into user-facing claims without verification. The port is built around the Vulkan path. Keep performance wording conservative: tested paths were playable; no benchmark was run; first launch may compile shaders.

---

## 5. README requirements

### 5.1 What the README must answer

1. What is this, and is it official?
2. Which package do I download, and how do I verify it?
3. Will it work on my console/firmware?
4. How do I install, update, and uninstall it?
5. What happens to saves and add-ons?
6. How do I install add-ons both ways?
7. Which add-on types work, and which do not?
8. What controls does the port use?
9. What was actually tested?
10. What is implemented but unverified?
11. What should I not expect?
12. How do I build from source?
13. Where does data live?
14. What licenses/credits apply?

### 5.2 Tone and structure

- Plain technical English.
- Short paragraphs, tables where they reduce ambiguity.
- No emojis.
- No “seamless,” “amazing,” “just works,” “console-quality,” “fully optimized.”
- No fake benchmarks.
- No vague “some mods may not work” without explaining why.
- Do not bury the controls/graphics warning.
- State limitations once where relevant and keep a consolidated caveat list.
- Exact filenames, versions, hashes.
- Do not include internal test-console IPs, FTP credentials, local `/home/leo` paths in public install instructions, or internal logs meaningless to players.
- The README must stand alone without the port engineering docs.

### 5.3 Suggested outline

1. **Title/description** — unofficial PS4 port, standalone package, tested on PS4 slim 13.52, not affiliated with Sony/STK.
2. **Release box** — version, package name, size, SHA-256, release link, verified summary.
3. **What works** — verified table/list.
4. **Install** — download/checksum, remove old app, install via XMB, launch, uninstall, free space.
5. **Add-ons** — STK 1.5 model, curated path, manual path, supported types, scan paths, limits, dates caveat.
6. **Controls** — default mapping, split-screen setup, controls settings untested.
7. **Caveats/untested** — controls, graphics, online, one console, track/arena/soccer import, IME/date/close, add-on compatibility, v0.10 withdrawn, no benchmark.
8. **Build from source** — prerequisites, ps4-kit, assets, build/package commands, `PS4_EXTERNAL_DATA=OFF`, self-built package is not the tested artifact.
9. **Where data lives** — `/data/stk`, `/app0`, uninstall/reset warnings.
10. **Technical notes** — Vulkan/VideoOut, audio, input, shader cache, 1920x1080; link engineering docs.
11. **Credits/license** — GPLv3 code, mixed assets, ps4-kit/Mesa/SDL2/OpenOrbis, unofficial disclaimer.
12. **Docs** — links to `ps4/README.md`, `ps4/PORTING.md`, `ps4/PORT-NOTES.md`, release notes.

### 5.4 Facts easy to get wrong

- Package is `1,161,756,672` bytes (about 1.08 GiB), not an approximate number presented as exact.
- Public version `v0.11.0`; package internal version `00.11`.
- Title ID `STKR00001`; content ID `IV0000-STKR00001_00-STKPORT000000000`.
- Test firmware `13.52`, not “latest.”
- Standalone package; no asset upload/FTP.
- `/data/stk` is persistent; `/app0` is read-only.
- Uninstall app is not the same as deleting `/data/stk`.
- `v0.10.0` withdrawn; no fallback.
- No standalone library/music/cup add-on type in STK 1.5.
- Arenas/soccer fields install under `tracks/`.
- Manual import accepts `.zip`, not `.7z`/`.rar`.
- XML names are lowercase and case-sensitive: `kart.xml`, `track.xml`.
- Manual import scans at startup; copy then launch/restart.
- Importer does not download missing dependencies/assets.
- Curated catalogue needs network; manual mods do not.
- Date fix not visually verified.
- README release link 404s until release exists.

---

## 6. Verified feature details

### 6.1 Install and launch

The standalone package installs through the PS4 package installer and launches from the home screen. It contains `/app0/data`; no external asset tree, eboot-only upload, or FTP service is needed. The package is large because it includes the game assets.

### 6.2 Main menu/tutorial

Main menu renders and navigates with DS4. Tutorial loads and is playable. Earlier builds had tutorial freezes/title overlay/scissor issues; the tested build gets through those paths. Do not claim every menu/settings panel/tutorial branch was exhausted.

### 6.3 Local races

Local races were played. Safe to say local race play works on the tested console. Do not publish a track compatibility matrix.

### 6.4 Split-screen

Two-player split-screen tested with two DS4s and two signed-in local users. Both raced. Input layer supports four pad slots internally, but only two-player split-screen verified. Explain that each player needs a signed-in local user; sign both in before launching if the second pad is not recognized. Do not promise 3–4 player split-screen.

### 6.5 Controls

| Action | DualShock 4 |
|---|---|
| Accelerate | Cross |
| Brake/reverse | Square |
| Steer left/right | Left stick left/right |
| Drift/hop | Circle (default STK mapping) |
| Use item | R1 |
| Look back | L1 (default STK mapping) |
| Pause | Options |
| Menus | D-pad/left stick, Cross confirm, Circle back |

This reflects defaults and tested driving/menu paths. STK may expose more actions/remapping internally, but the PS4 port's controls settings screen was not tested. Do not claim remapping works or persists. Do not claim touchpad/gyro/lightbar/PS button/motion/keyboard/mouse. Recommend defaults.

### 6.6 Audio

Audio works in tested paths. Earlier music slowdown/crackle was addressed. Do not claim every music track, voice line, or output device tested.

### 6.7 Saves/settings

Port pins writable data root to `/data/stk` and save dir to `/data/stk`. Profiles/settings/saves persist across launches in tested paths. `/app0` read-only. Shader cache under `/data/stk/cache`. Do not claim survive factory reset or migration from every build. Uninstall does not necessarily delete `/data/stk`.

### 6.8 Curated add-ons

In-game Add-ons can browse STK 1.5 catalogue, download, install, use. Tested with Among Us kart and race. Requires network and reachable official service; availability not guaranteed forever. Downloads go under `/data/stk/supertuxkart/addons`. Do not tell users to manually unpack curated downloads.

### 6.9 Manual kart add-on

Mario Kart kart ZIP `mariokart_06315.zip` copied to manual import area, imported at startup, appeared, raced. Mod assets are not part of game package. Incomplete ZIPs may look wrong/fail; importer does not repair content.

---

## 7. Add-on system: complete behavior

### 7.1 Supported types

| Type | Identifying file/attribute | Install directory |
|---|---|---|
| Kart | `kart.xml` | `.../addons/karts/<name>/` |
| Track | `track.xml` | `.../addons/tracks/<name>/` |
| Battle/CTF arena | `track.xml` with `arena="Y"` | `.../addons/tracks/<name>/` |
| Soccer field | `track.xml` with `soccer="Y"` | `.../addons/tracks/<name>/` |

Notes:

- STK 1.5 has no standalone library/music/cup add-on type. `<library>` is scene content inside a track.
- Arenas and soccer fields install under `tracks/`; game recognizes XML attributes.
- Kart ZIP needs `kart.xml` at root of kart dir/ZIP; track family needs `track.xml`.
- XML names lowercase/case-sensitive.
- ZIP may contain one add-on at root, one in a single top-level folder, or a collection under `karts/`/`tracks/`, within depth limit.
- STK 1.5-era content; very different versions may be incompatible even if imported.
- No missing assets/XML repair.

### 7.2 Path 1: in-game curated menu

1. Connect PS4 network.
2. Launch game.
3. Open Add-ons.
4. Browse/search catalogue.
5. Download/install.
6. Files go to persistent add-ons dir.
7. Use in appropriate mode.

Tested with Among Us kart. Uses official catalogue, not manual importer. Catalogue is not every mod on the internet; service availability can change; every item not tested; respect add-on licenses.

### 7.3 Path 2: manual drag-and-drop / copy

“Drag and drop” means copying a ZIP/folder via file manager/FTP/USB, not dropping into a running game.

1. Obtain correctly packaged STK 1.5 add-on.
2. Ensure `kart.xml` or `track.xml` in supported layout.
3. Copy `.zip` or unpacked mod folder to a scan path.
4. If USB, mount before launching.
5. Launch; importer runs at startup.
6. Wait for import; large mods take time.
7. Open installed content/Add-ons and use.
8. If absent, check layout/log and restart.

Importer leaves source in place. Copies into game add-ons dir. Unchanged source skipped by state file. Changed source imported again, replaces same-name installed directory.

Internal scan roots:

```text
/data/stk/mods
/data/stk/addons
/data/mods
/data/addons
/data/SuperTuxKart/mods
/data/supertuxkart/mods
/data/STK/mods
```

USB roots `/mnt/usb0` through `/mnt/usb7`; under each it checks `mods`, `addons`, `SuperTuxKart/mods`, `SuperTuxKart/addons`, `supertuxkart/...`, `STK/...`, `stk/...`, `PS4/...`, `ps4/...`, and `tracks/`/`karts/` collections. Simple README recommendation: internal `/data/stk/mods`; USB `mods` folder at drive root.

Scan depth 4 for add-on roots. Skips `.`, `..`, `__MACOSX`, `installed`, `Installed`. ZIP extension case-insensitive; XML lowercase. Root-XML ZIP uses archive basename as install dir fallback. Root-XML shape common but only tested Mario ZIP confirmed.

### 7.4 Import mechanics/safety

1. Extract ZIP to temp staging or use source folder.
2. Validate at least one `kart.xml`/`track.xml` root.
3. Copy tree to `.ps4-new` beside destination.
4. Refuse symlinks; do not follow outside mod.
5. Publish: rename old dest `.ps4-old`, rename fresh into place, delete old.
6. If fresh rename fails, restore old where possible.
7. Record source path/size/mtime/content stamp in `/data/stk/mods/.ps4-imported`.
8. Preserve source archive/folder.

Limits:

- ZIP only for archives (no 7z/rar/tar).
- Scan depth 4.
- Lowercase XML.
- One installed dir per add-on name; same-name replaces.
- No dependency resolution/missing-assets download.
- Not guaranteed for other STK versions.
- Not every archive layout recognized.
- Large mods need staging space/time.
- Not a security sandbox beyond symlink refusal/path structure. Install trusted mods.

Accurate claim: correctly packaged STK 1.5 kart/track-family add-ons, subject to limits. Not “any STK mod.”

### 7.5 Local visibility/dates

Add-ons screen only lists entries known to manager; copying files alone is not enough. Port adds local registration for installed karts/tracks/arenas without catalogue entries. Port repairs local dates: constructor accepts install date; manager creates local entries; zero/missing date set from installed dir mtime. Expected Mario date around `21/11/2026`, but no final screenshot/log. Treat as implemented, not hardware-verified. Do not tell users to edit XML dates.

### 7.6 Compatibility guidance

- Prefer curated catalogue for known-compatible content.
- Use STK 1.5-compatible packages.
- `kart.xml`/`track.xml` at root or single clean top-level folder.
- Do not uppercase XML.
- Importer will not fix missing assets.
- One mod at a time when troubleshooting.
- Remove mod folder and state entry to clear a bad import; don't delete all `/data/stk` casually.
- Failed import should leave last good version; report if atomicity fails.

### 7.7 Source references

- `ps4/ps4_mods.cpp` — 968-line importer: scan roots, ZIP staging, XML discovery, copy/publish, state, fallback naming, symlink refusal.
- `ps4/ps4_mods.hpp` — entry point.
- `src/main.cpp` — `ps4_install_mods()` ~2035; `checkInstalledAddons()` ~2440.
- `src/addons/addon.hpp` — local constructor, `getTypeDirectory()` maps arena to tracks.
- `src/addons/addon.cpp` — local constructor line 118; date accessors.
- `src/addons/addons_manager.cpp` — local registration/zero-date repair.

Do not claim a separate arena directory.

---

## 8. Controls/input details

Default controls table in 6.5. Say “default” and “tested paths”; do not promise every STK action mapped.

Port reads DS4 through PS4 pad API into STK input manager. Four pad slots internally; verified split-screen two. Each player needs signed-in user; pad released on sign-out.

Split-screen instructions:

1. Sign in both local users before launching.
2. Connect both DS4s.
3. Start local split-screen race.
4. Player 1 gets first assigned pad; player 2 second.
5. If second pad unrecognized, sign both in at PS4 user screen and relaunch.

Do not claim second controller without second signed-in user. Do not claim controls remapping. Defaults are supported configuration. No keyboard/mouse/touchpad/gyro/motion/wheels/third-party controllers.

Implementation notes (not user promises):

- Cross edge suppressed on first race frame so kart selection does not accelerate/fire item.
- Pads paused while IME open.
- Signed-out user's pad released.
- Open failures retried.
- Four slots.

Only mention if a controller troubleshooting subsection needs it. Do not overstate four-slot support as four-player testing.

---

## 9. Install/uninstall/saves/data

### 9.1 Player install

1. Download `SuperTuxKart-PS4-v0.11.0.pkg`.
2. Download `.sha256`.
3. Verify.
4. Uninstall older PS4 SuperTuxKart app if present; keep `/data/stk` for saves/add-ons.
5. Install through PS4 package installer.
6. Launch from home screen.

Standalone; no asset copy/FTP/developer eboot.

### 9.2 Checksum commands

Linux/macOS:

```bash
sha256sum SuperTuxKart-PS4-v0.11.0.pkg
# or
shasum -a 256 SuperTuxKart-PS4-v0.11.0.pkg
```

Windows PowerShell:

```powershell
Get-FileHash .\SuperTuxKart-PS4-v0.11.0.pkg -Algorithm SHA256
```

Expected hash:

```text
953676340072d488bf1b99b6ad7d8c02ed1dc20844f1d1bf6c899a74905c827c
```

Hash proves download matches published artifact, not Sony certification.

### 9.3 Uninstall/reset

Uninstalling app removes package, not necessarily `/data/stk`. Full reset requires removing game data separately, losing saves/settings/add-ons/cache. For update, uninstall old app if needed and keep data. v0.10.0 withdrawn; no migration bridge.

### 9.4 Data locations

- `/app0` read-only packaged data/executable.
- `/data/stk` writable save/config root.
- `/data/stk/cache` RADV shader/pipeline cache.
- `/data/stk/supertuxkart/addons` installed add-ons.
- `/data/stk/mods` manual import source.
- `/data/stk/mods/.ps4-imported` importer state.
- `/data/stk/config-0.10` config dir (if useful).
- `/data/stk` also `users.xml`/`players.xml` and logs.

Do not publish test console IP/FTP details.

### 9.5 Save caveats

Local only on `/data/stk`; no cloud sync, cross-firmware migration, region/version import tested. Port pins `SUPERTUXKART_SAVEDIR=/data/stk`, `XDG_DATA_HOME=/data/stk`, release `SUPERTUXKART_DATADIR=/app0`. Do not claim every older save compatible.

---

## 10. Build/package pipeline

### 10.1 Layout

```text
/home/leo/Desktop/SuperTuxKart PS4/
  stk-code/
    out/
      SuperTuxKart-PS4-v0.11.0.pkg
      SuperTuxKart-PS4-v0.11.0.pkg.sha256
      IV0000-STKR00001_00-STKPORT000000000.pkg
  stk-assets/
    tracks/  (44 top-level track directories in checkout used)
```

Release repo: `/home/leo/stk-ps4-github`. Build tree source files matched release commit changed files before commit. Do not modify external build tree.

Build dir `/home/leo/stk-ps4-release` used because source path contains spaces. `ps4/build.sh` intentionally chooses a different build dir; don't “fix” for this release.

### 10.2 Toolchain

- `ps4-kit` environment
- clang-21 / ld.lld-21 PS4 target
- PS4 sysroot/OpenOrbis
- patched Mesa/RADV for PS4
- env script typically `$HOME/cbfd-build/env.sh`
- `PS4_SYSROOT`, `OPENORBIS`, `PS4_MESA_BUILD`, `PSB`
- SDL2 port layer
- Vulkan PS4 graphics path

Exact versions in `ps4/PORTING.md`. Read before changing build instructions. Don't claim “any clang.”

### 10.3 Build config

Key options:

- `PS4_PORT=ON`
- Release build
- `NO_SHADERC=OFF`
- `USE_MOJOAL=ON`
- `USE_WIIUSE=OFF`
- `USE_GLES2=OFF`
- `BUILD_RECORDER=OFF`
- `USE_SYSTEM_ENET=OFF`
- `USE_SYSTEM_SQUISH=OFF`
- `USE_SYSTEM_MCQP=OFF`
- `USE_SYSTEM_SQLITE3=OFF`
- `DISABLE_RPC`
- `CMAKE_BUILD_TYPE=Release`
- `STK_VERSION=00.11`
- `PS4_EXTERNAL_DATA=OFF` for standalone

`PS4_EXTERNAL_DATA=OFF` mandatory for public package; compiles `/app0` data root and packages full assets. `PS4_EXTERNAL_DATA=ON` is developer build reading `/data/stk/data`, not release.

Port build applies PS4 platform CMake, pthread/semaphore `--wrap`, SDL/Vulkan WSI, input backend, IME, tracing, post-build data staging.

### 10.4 Build/package commands (do not run)

```bash
cd "/home/leo/Desktop/SuperTuxKart PS4/stk-code"
STK_VERSION=00.11 BUILD_DIR=/home/leo/stk-ps4-release bash ps4/build.sh
STK_VERSION=00.11 BUILD_DIR=/home/leo/stk-ps4-release bash ps4/pkg.sh
```

`pkg.sh`: requires `PS4_EXTERNAL_DATA=OFF`, `stk-assets/tracks`/full assets, `sce_sys/about/right.sprx`; stages executable/data/sce_sys; writes content-ID package; hardlinks friendly filename; validates. Do not run now.

### 10.5 Why large

Contains PS4 executable/eboot, STK code data, full `stk-assets`, `sce_sys` metadata/icons/right file, standalone `/app0/data`. ~1.16 GB expected; not corruption.

### 10.6 Pitfalls

- Without `stk-assets/tracks`: invalid standalone.
- Missing `right.sprx`: package build/validation fails.
- `PS4_EXTERNAL_DATA=ON`: developer package expecting `/data/stk/data`; not public.
- Incomplete assets: black screen/missing-data failure possible.
- Rebuild changes hash; don't substitute.
- `out` gitignored; don't commit 1.16 GB.
- Upload as release asset, not repo.

### 10.7 Build section in README

State homebrew toolchain knowledge required; link `ps4/PORTING.md` for exact prereqs; generic commands; self-built package is not tested artifact; `PS4_EXTERNAL_DATA=OFF` for standalone; `stk-assets` checkout/default `../stk-assets`; not a one-line desktop build. Don't dump every CMake flag.

---

## 11. Port architecture/runtime

### 11.1 Graphics

STK Vulkan renderer through PS4 SDL2/Vulkan WSI and VideoOut. 1920x1080 surface. Not OpenGL ES/software. Earlier incomplete swapchain/present, title overlay/scissor, pipeline stalls, tutorial freezes addressed. Don't describe internal fixes as features. README can say Vulkan via VideoOut, 1920x1080. Don't claim 4K/HDR/VRR/selectable resolutions/presets/stable frame rate/all effects. Graphics settings untested; leave defaults.

### 11.2 Audio

SDL audio, 44.1 kHz STK mix, 48 kHz device path, small buffers. Audio worked; earlier crackle addressed. Don't claim bit-perfect/surround/all devices; audio settings were tested and work.

### 11.3 Input

Reads PS4 pads into STK input manager; tracks signed-in users, opens per user, retries, suppresses first-frame Cross edge, pauses for IME. Only two-player split-screen/default controls hardware-tested. Don't claim full remapping/four-player.

### 11.4 Save/data env

Pins `SUPERTUXKART_DATADIR=/app0`, `SUPERTUXKART_SAVEDIR=/data/stk`, `XDG_DATA_HOME=/data/stk`, `MESA_SHADER_CACHE_DIR=/data/stk/cache`. Explains persistence/no accidental developer data tree. Cache dir created at startup. Optional watchdog logging is debug-only; not player README.

### 11.5 IME

PS4 system IME for text fields; pauses pads while open. Implemented, not final-matrix verified. Say implemented if mentioned.

### 11.6 Close

Close request path exists; repeatable final-package shutdown test not recorded. Don't claim clean shutdown verified.

### 11.7 Other

Disables Discord RPC; PS4 threading/semaphore wrappers; trace/watchdog; SDL2/Vulkan patches; engineering details in port docs. Not Sony SDK/endorsed. GPLv3 code/mixed assets. Keep public technical notes short and link docs.

---

## 12. Existing docs/source map

### 12.1 Top-level

- `README.md` — current public README, 393 lines, 10 H2 sections. Strong draft, not untouchable. User wants better final version.
- `RELEASE_NOTES_v0.11.0.md` — 165 lines, release-body draft: download, highlights, verified, implemented-not-verified, install, add-ons, caveats, build, license.
- `RELEASE_NOTES_v0.10.0.md` — withdrawn; don't use as current except to explain withdrawal.
- `README.stk.md` — upstream STK readme; don't overwrite.
- `COPYING` — GPLv3 code/mixed asset notice.
- `HANDOFF.md` — this file, internal/untracked.

### 12.2 Port docs

- `ps4/README.md` — 167 lines: build, controls, add-ons, known issues.
- `ps4/PORTING.md` — 257 lines: toolchain, CMake, Vulkan, SDL, audio, input, packaging, runtime env.
- `ps4/PORT-NOTES.md` — 383 lines: runtime history/evidence, present path, graphics debugging, shader cache, tutorial/title, audio, input/split-screen, add-ons, logs.

`PORT-NOTES` most detailed runtime evidence; `PORTING` build integration; `ps4/README` short overview. If conflict, prefer conservative tested matrix here.

### 12.3 Port source

- `ps4/build.sh`
- `ps4/pkg.sh`
- `ps4/ps4-platform.cmake`
- `ps4/ps4-post.cmake`
- `ps4/ps4_mods.cpp` / `.hpp` (968-line importer)
- `ps4/ps4_input.cpp`
- `ps4/ps4_ime.cpp`
- `ps4/ps4_trace.cpp`
- `ps4/ps4_sdl_vulkan.cpp`
- `ps4/ps4_threads.cpp`
- `ps4/tools/preflight.sh`
- `ps4/deploy.sh` (developer eboot/data upload; not the release package path)
- `ps4/pull-logs.py`, `ps4/push.py`, `ps4/upload-data.py` (developer test helpers; not release assets)
- `ps4/SDL_API_SURFACE.md` (SDL/Vulkan WSI notes)

### 12.4 Game source changes

Release commit includes 15 changed files. Important: top-level README/release notes; port README/PORTING/PORT-NOTES; importer; input; IME; trace; POST CMake; `src/addons/addon.*`; `addons_manager.cpp`; `main.cpp`. Docs-only changes don't affect package. If tag decision after docs commit, verify no non-Markdown changes.

### 12.5 No CI

No GitHub Actions release workflow. Release is manual: verify artifact, draft, upload, verify, publish. Don't invent pipeline.

---

## 13. GitHub release procedure

### 13.1 Preflight

```bash
cd /home/leo/stk-ps4-github
git status --short
git rev-parse HEAD
git rev-parse main
git rev-parse ps4-work
git rev-parse 'v0.11.0^{}'
git cat-file -t v0.11.0
git log -1 --oneline
gh auth status
gh release view v0.11.0
```

Expected before release: clean except HANDOFF; HEAD/main/ps4-work/tag target `6f02f58` unless deliberate docs commit; annotated tag; release not found.

Verify package:

```bash
cd "/home/leo/Desktop/SuperTuxKart PS4/stk-code/out"
sha256sum -c SuperTuxKart-PS4-v0.11.0.pkg.sha256
stat -c '%s %n' SuperTuxKart-PS4-v0.11.0.pkg
sha256sum SuperTuxKart-PS4-v0.11.0.pkg
```

Expected values in section 3.2. Mismatch = stop.

### 13.2 Finalize docs

Write README and release notes. Keep exact package/test truth. Update README release link after release exists.

If committing docs:

```bash
git add README.md RELEASE_NOTES_v0.11.0.md ps4/README.md ps4/PORTING.md ps4/PORT-NOTES.md
git commit -m "Polish v0.11.0 documentation"
git push github main
```

Do not add `HANDOFF.md` unless user asks; it contains internal test-console details. Do not add package. If not committing docs, the repo README stays old; user wants final README, so commit/push expected.

### 13.3 Tag decision

Follow 2.3. Recommended leave tag at `6f02f58`. Move only before release object exists and only if user explicitly wants final docs in tag, after checking only Markdown changed. Never move after publication.

### 13.4 Create draft

```bash
cd /home/leo/stk-ps4-github
gh release create v0.11.0 \
  --draft \
  --verify-tag \
  --title "SuperTuxKart for PS4 v0.11.0" \
  --notes-file RELEASE_NOTES_v0.11.0.md
```

Do not omit `--draft`. If draft exists, inspect instead of duplicating:

```bash
gh release view v0.11.0 --json tagName,name,isDraft,assets,url
```

Remove/replace wrong assets deliberately; don't publish duplicates/partial set.

### 13.5 Upload

```bash
gh release upload v0.11.0 \
  "/home/leo/Desktop/SuperTuxKart PS4/stk-code/out/SuperTuxKart-PS4-v0.11.0.pkg" \
  "/home/leo/Desktop/SuperTuxKart PS4/stk-code/out/SuperTuxKart-PS4-v0.11.0.pkg.sha256"
```

~1.16 GB; upload takes time. Do not assume a timeout/blank terminal means success. If CLI times out, inspect draft assets. Re-running may need `--clobber` for same filename.

Do not upload `app.pkg.backup`, `optionsfix`, content-ID hardlink, source archives, `HANDOFF.md`, logs, older candidates.

### 13.6 Verify assets

```bash
gh release view v0.11.0 --json tagName,name,isDraft,url,assets
```

Check: draft true before publication; package name/size exact; checksum name exact/95 bytes; no duplicate/extra; tag v0.11.0. Compare digest if API exposes; otherwise size+local checksum minimum. Download package if bandwidth allows and hash it. Verify checksum asset:

```bash
gh release download v0.11.0 \
  --pattern 'SuperTuxKart-PS4-v0.11.0.pkg.sha256' \
  --dir /tmp/stk-release-check
cat /tmp/stk-release-check/SuperTuxKart-PS4-v0.11.0.pkg.sha256
```

Must reference correct filename/hash. Do not publish if missing/truncated/old name.

### 13.7 Publish

```bash
gh release edit v0.11.0 --draft=false
```

No `--prerelease`. Then:

```bash
gh release view v0.11.0 --json tagName,name,isDraft,isPrerelease,url,assets
```

Confirm draft false, prerelease false, URL live, both assets/sizes, final body. Open URL; verify README link resolves.

### 13.8 Failures

- Upload fails: keep draft; don't publish partial/no checksum; report exact failure; retry missing asset.
- Checksum mismatch: stop; don't publish; don't “fix” hash to match bad upload.
- Tag mismatch: stop; don't move after publication; before publication decide leave/move.
- Wrong package: delete wrong asset, upload exact, verify; don't leave both.
- Auth failure: stop/report; don't ask for token in chat.
- GitHub outage: keep draft/report; don't claim live.

### 13.9 Forbidden

- Publish before docs final.
- Empty draft.
- Pre-release.
- Second tag.
- Force-push main.
- Push origin.
- Rebuilt package.
- v0.10.0.
- Commit 1.16 GB package.
- Expose test console IP/FTP in public docs.
- Claim complete before assets verified.

---

## 14. Release notes guidance

`RELEASE_NOTES_v0.11.0.md` is the 165-line body draft. Rewrite for clarity if useful, but keep:

- version + one-sentence description;
- unofficial PS4 port;
- exact package name/size/SHA-256;
- standalone package;
- install/uninstall basics;
- verified hardware behavior;
- short implemented-but-unverified list;
- both add-on paths;
- important caveats in body, not only README;
- build/license links;
- no internal FTP/test-console/local paths/handoff;
- no full README paste; link it;
- final tense only after publication; correct “released” wording if publication fails.

Good release body ~120–220 lines, detailed but scannable.

---

## 15. README language/forbidden claims

Use:

- “Unofficial port”
- “Tested on a PS4 slim running firmware 13.52”
- “Standalone package”
- “Implemented but not independently verified”
- “Not part of the tested configuration”
- “Use the default controls”
- “Leave graphics settings alone for now”
- “Correctly packaged STK 1.5 add-ons”
- “The package contains the game data”
- “Saves and add-ons live under `/data/stk`”
- “v0.10.0 is withdrawn”

Avoid:

- “Officially supported”
- “Works on all PS4s”
- “Any mod”
- “All tracks”
- “60 FPS”
- “Fully optimized”
- “Bug-free”
- “Seamless”
- “Console-quality”
- “Just drag and drop” without the actual copy/restart path
- “Online multiplayer works”
- “Controls are fully remappable”
- “Graphics settings are configurable”
- “Final package fully re-tested after every change”

Keep out of “Verified working”: track/arena/soccer import; date display; IME; final close; 3–4 player split-screen; USB scan; unpacked folder; same-name replacement; root-XML fallback; controls/graphics settings; online multiplayer; performance benchmarks; other firmware/models.

Safe: install/launch; main menu/tutorial; local races; two-player split-screen with two users/DS4s; default driving/menu; audio in tested paths; curated Among Us install/race; manual Mario Kart ZIP import/race; saves/settings in `/data/stk`; standalone; implemented paths (kart/track import, arena/soccer acceptance, date repair, IME, close) marked implemented not verified; 1920x1080/Vulkan/shader cache technical; GPLv3/mixed assets.

Writing quality: concrete nouns/verbs; explain why caveats exist. Package large because assets. Uninstall old app because title/package changed. Keep `/data/stk` for saves/add-ons. Sign in both users for pad ownership. Lowercase XML because case-sensitive. Restart after manual copy because scan at startup. Importer doesn't repair missing assets. Controls/graphics defaults are supported. One console/firmware is porting reality. v0.10 withdrawn because wrong data layout. No generic STK history or repeated disclaimers.

---

## 16. Final checklist

1. Read current README, release notes, `ps4/README.md`, `ps4/PORTING.md`, `ps4/PORT-NOTES.md`.
2. Rewrite README to the quality/detail bar.
3. Keep every tested feature/caveat; don't promote unverified features.
4. Keep both add-on paths and supported-type table.
5. Mark controls/graphics settings explicitly untested.
6. Keep exact package name/size/hash.
7. Keep v0.10.0 withdrawn.
8. Verify local package checksum/size.
9. Decide tag question before creating release object. Recommended leave tag at `6f02f58`; final README on main.
10. Commit/push docs only if appropriate. Don't commit package/`HANDOFF.md`.
11. Create draft GitHub release for `v0.11.0` with final notes.
12. Upload exact package/checksum.
13. Verify asset names/sizes/checksum contents/metadata.
14. Publish with `gh release edit v0.11.0 --draft=false`.
15. Verify live page and assets.
16. Verify README release link.
17. Confirm tag still intended and no unintended files committed.
18. Report live URL, exact hash, docs commit, checks that couldn't run.

Do not claim complete if any step missing. Do not claim hardware verification for untested features. Do not rebuild. Do not publish v0.10.0. Do not expose internal test-console details in public docs.

The user wants the package released, not another plan. Write final docs, publish exact artifact, verify, report what is true.
