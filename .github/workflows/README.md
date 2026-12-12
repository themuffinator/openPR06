# openPR06 workflows

`openpr06-validation.yml` is the active build and validation workflow. Its Windows x64
and ARM64, Linux x64 and ARM64, macOS ARM64 (OpenGL and Metal bridge) and macOS Intel
x64 (OpenGL) jobs
build the engine, dedicated server, GL and Vulkan renderers (the macOS client links
its GL renderer statically), and the canonical unified `game_<arch>` module from the
in-tree `src/game/`, `src/Prey/` and `src/preyengine/` sources. The ARM64 and macOS
jobs follow openQ4's push-verification lanes: the ARM64 ones build natively on the
release's `windows-11-arm` and `ubuntu-24.04-arm` runners, and the macOS ones validate the staged binaries as the release
lanes do. It also checks the game source inventory and content pack
table, the `basepr/` runtime layout, the high-risk rebase source contracts, and
openPR06 desktop/icon payloads. Linux x64 test jobs run beside the build lanes:
**Full Test Suite (1/2)** and **(2/2)** share every `tools/tests` script through
`tools/validation/run_test_suite.py --shard` (the groups in
`tools/tests/suite_status.json` are skipped; any other failure, or a committed
file the suite changed, fails the push or pull request), and **Meson Unit
Tests** builds with `-Dbuild_native_tests=true` and runs `meson test`, the native
unit tests and the generator checks for the retained UI, its textures and the menu
scene, skipping Meson's `known-failure` suite (tests that already fail on main).
Both upload their logs as an artifact when they fail.

`manual-release.yml` publishes openPR06 releases. It is adapted from openQ4's and
builds openQ4's desktop release set: Windows x64 and ARM64 (zip, Inno Setup installer
and PDB symbols), Linux x64 and ARM64 (`.tar.xz`, AppImage with `.zsync`, and detached
debug symbols; ARM64 is a `-preview`), and macOS ARM64 in OpenGL and Metal-bridge
variants (unsigned `-unsigned.tar.gz` app bundles and dSYMs, or signed, notarized DMGs
once the `MACOS_DEVELOPER_ID_*` and `MACOS_NOTARY_*` secrets exist). Run it by hand
from `main` or a `release/*` branch with `version_override` (for example `0.15.0`).
The metadata job derives the lane matrix and the exact asset list together; the
release job checks that set and every runtime archive's contents, generates the
changelog from `docs/dev/releases/<tag>.md`, and creates the GitHub release as a
draft. Set `draft` to false to publish. openQ4's Android APK, Discord step,
standalone content packs, signed update manifest and assetless runtime smokes are left
out; the file's header says why.

The inherited openQ4 Linux ARM64 cross-build (`linux-arm64-cross.yml`), macOS
debug, macOS sanitizer and macOS Universal2 candidate workflows are retained only as
reference fixtures for the release-lane rebuild. They are manual-only, clearly named
`DISABLED`, and every job has an unconditional false gate because they still assume
openQ4's split `game-sp`/`game-mp` modules, package names and Quake 4 content. Their
contract steps call only checks that pass on openPR06 (macOS renderer startup guards,
filesystem case segments, the sanitizer source contract); the openQ4 macOS policy,
packaging and evidence tests they used to call are listed as `deferred-release-lane`
in `tools/tests/suite_status.json`, and the ones that only checked openQ4 game code or
these files' openQ4 shape were removed (issue #62). The Universal2 candidate's
`macos_dedicated_server_smoke.py` still expects openQ4's server and module names.
Remove the gates only after rebuilding source pinning, package assertions, signing, and
runtime smoke tests around the in-tree game library, `game_<arch>`, and `basepr/`.
openQ4's commit and push verification workflows are not carried; their openPR06
equivalent is `openpr06-validation.yml`.
`android-build.yml` came with the upstream engine merge and now builds and
verifies an openPR06 arm64 APK for PREY. It is not in `manual-release.yml` yet:
release signing (`signing: release`, the default) needs secrets and a
certificate openPR06 does not have, and `signing: ci` signs with a throwaway key
for testing only. See `docs/dev/android-build.md` (openPR06 status). Active
validation's `android-host` job runs the Android host, touch and GLES checks
that openQ4's push verification runs (host-compiled harnesses, no NDK); it does
not build the APK.

`discord-release.yml` only reacts to an already-published release. It does not build or
publish artifacts. It is off unless the repository variable `DISCORD_RELEASE_ENABLED` is
`true` (with the `DISCORD_RELEASE_WEBHOOK` secret set); 0.15.0 was published without it.
