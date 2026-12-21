# Changelog

All notable changes to argus-updater are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/), and the project
follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

Each release is a git tag `vX.Y.Z`: CI builds the version-pinned image (`:X.Y.Z`, `:X.Y`) and
publishes a GitHub Release from the matching section below. The tag build fails if the section is
missing, so add it before tagging. Pushes to `main` that touch `deploy/updater/` publish `:latest`
without a Release; collect those changes under **Unreleased** until the next tag.

---

## [Unreleased]

## [0.2.32] - 2026-12-21

### Changed
- **Base image: Alpine Linux 3.25 refreshed** to its current build, with the packages and
  security fixes published since 0.2.31. Nothing changes in what the updater does.
- **CI:** softprops/action-gh-release 3.0.6.

## [0.2.31] - 2026-12-08

### Changed
- **Base image: Alpine Linux 3.25** (was 3.24), with its current packages and security fixes.
  Nothing changes in what the updater does: the tests ran against the new image, and the
  untagged `:latest` build of it has run on a probe since 2026-12-08.
- **CI:** softprops/action-gh-release 3.0.5 and sigstore/cosign-installer 4.1.4.

## [0.2.30] - 2026-11-17

### Added
- **A swap a power cut interrupted is put back.** The swap stops the running container, parks it,
  then creates and starts the new one. A power cut (or the updater stopped) in the middle left
  nothing running under that name, and Docker does not restart a container that was stopped on
  purpose: a proxy stayed down until someone started it by hand on the box. The swap now leaves a
  note before it stops anything and removes it when it ends. A sidecar that finds the note on its
  next round puts the previous container back (its name, should it be parked; the half-made new
  one goes) and starts it, then tells Argus: the update reads failed, with "the update to ... was
  cut short (a power cut, or the updater was stopped half way): the previous proxy was put back and
  runs again", and is tried again like any other. The core's updater does the same for the core.
  Not covered: an updater's own update, whose helper is not started again after a cut; what it
  watches over keeps running.

## [0.2.29] - 2026-11-17

### Fixed
- **Docker's reason keeps its telling part.** Found by the new test below, on its first run against
  a real Engine: Docker wraps what the runtime said in a chain of "... failed:" and the cause comes
  last, so the cut at 180 characters dropped it. A new image whose program isn't there read
  "the new container failed to start (failed to create task for container: ... error during
  container init: exec) - rolled back". The wrapping now goes, a container id is cut to the 12
  characters `docker ps` shows, and a reason that is still too long keeps both its ends. The same
  failure now reads "... failed to start (exec: "/the-program": stat /the-program: no such file or
  directory) - rolled back".

### Changed
- **The swap is tested against a real Docker Engine on every pull request.** The unit test fakes the
  Engine API, so it could not show what Docker really answers. `test/swap_live_test.sh` runs the
  image the pull request has just built against a throwaway container: a swap that works, a leftover
  `<name>_old` removed (never started, or stopped), one refused (it runs, or is another image) with
  nothing touched, and a new image Docker cannot start, rolled back with Docker's own words. No
  change to the image.

## [0.2.28] - 2026-11-17

### Fixed
- **A swap the Docker Engine refuses says Docker's reason.** When Docker refused to rename the old
  container, create the new one or start it, the updater rolled back but reported only the step
  ("could not create the new sidecar container"), and a refused rename wasn't noticed at all, so the
  reason named the step after it. Each of the three now carries what Docker said, for example
  "the new proxy failed to start (... port is already allocated) - rolled back". A refused start is
  also seen at once instead of after the health check's wait.
- **A leftover `<name>_old` container no longer blocks updates.** The swap parks the running
  container under that name; one already there (left by an update that was cut short, or made by
  hand) made every update fail half way and roll back. The updater now looks before it stops
  anything. What an update leaves behind (a container that isn't running and is the same image, at
  whatever version) is removed and the update goes on, with a line in the log, so nobody has to
  clean up on the box. One that runs, or is another image, isn't the updater's to remove: the update
  is refused with the reason ("a container named ..._old already exists and is not what an update
  leaves behind (it is running): remove or rename it, then update again") and the running container
  is left untouched.

## [0.2.27] - 2026-11-17

### Added
- **A probe's sidecar tells Argus why an update didn't take.** When it refuses an image (the pull
  failed, the digest or the signature didn't check) or rolls one back (the new version didn't start
  healthy), the reason goes out with its next check-in, a few seconds later, as `update_result`:
  for the probe's update and for the sidecar's own. Argus (core releases after 0.9.24) shows it on the Updates
  page and in the notice; until now it was only in the sidecar's log, and Argus could say no more
  than "still on the old version" twenty minutes later. An older core ignores the field.

### Changed
- The short-lived helper that swaps a probe's sidecar (`<sidecar name>-selfupdate`) is no longer
  removed the moment it ends: it stays until the sidecar's next round, a few seconds to a few
  minutes, which reads how it went and removes it.

## [0.2.26] - 2026-11-17

### Fixed
- **A probe on arm64 (a Raspberry Pi, a NanoPi) can update again.** The arm64 image carried the
  x86 build of `cosign`, the tool that checks an image's signature, so a sidecar there could not
  check any image and refused every update, its own and its probe's: the Updates page showed
  "update failed" and the sidecar's log "can't execute 'cosign': Exec format error". Every arm64
  image from 0.2.21 to 0.2.25 has it; x86 was never affected. The build now takes the binary for
  the image it is building and checks the file itself.
- A sidecar already running one of those versions on arm64 cannot fetch this fix by itself, since
  it refuses every image. Replace it once on the box, with its own container name:
  `docker run --rm --pull always -v /var/run/docker.sock:/var/run/docker.sock
  -e ARGUS_UPDATER_MODE=probe-recreate -e ARGUS_RECREATE_TARGET=<sidecar container name>
  -e ARGUS_RECREATE_TAG=latest ghcr.io/g-guglielmi/argus-updater:latest`. `--pull always` matters:
  without it Docker starts the old image the box already has, which refuses again. It keeps the
  sidecar's settings; updates work from the Updates page again afterwards.

## [0.2.25] - 2026-11-16

### Security
- **Rebuilt on current Alpine packages.** The image's Docker CLI (`docker-cli`) moves from 29.9.2
  to 29.9.3, which fixes two high-severity denial-of-service bugs in libraries it bundles
  (CVE-2026-116587 in go-jose, CVE-2026-116591 in klauspost/compress). The weekly image scan
  flagged them. No change to the updater itself.

### Changed
- CI only: `softprops/action-gh-release` 3.0.4, `docker/login-action` 4.8.0,
  `sigstore/cosign-installer` 4.1.3.

## [0.2.24] - 2026-11-05

### Fixed
- **A new version that crashes on start is rolled back within seconds, and the failure says why.**
  The health check waited its whole 90 seconds while a broken core restarted over and over; it now
  rolls back once the new container has restarted 3 times (`ARGUS_VERIFY_MAX_RESTARTS`), or when it
  stopped and stays down. The failure in Updates carries the container's last telling log line (a
  crash's first line), since its logs go with it on the rollback. The same for probe updates.

## [0.2.23] - 2026-11-04

### Fixed
- **A probe's sidecar is back within seconds after a core restart.** A check-in that got no answer
  (Argus restarting during its own update, the network gone) made the sidecar sleep its whole round,
  5 minutes, so probe updates queued right after a core update waited for it, and every sidecar
  slept in step. It now tries again after 15 seconds, then 30, 60, ... up to its round.

## [0.2.22] - 2026-11-04

### Added
- **A probe's sidecar reports where its LAN address comes from.** It tells Argus the kind of Docker
  network the proxy is on: on a macvlan or an ipvlan (a dedicated address, like Unraid's br0) or
  the host's network, the proxy's own address is the LAN one. On a bridge the proxy sees only its
  own 172.x address, so the Probes page had no LAN address for it, or the address of whatever NAT
  sat on the way (a Tailscale exit node, a VPN router); the sidecar now runs its own image once with
  the host's network (about a second, `<sidecar name>-addr`, removed when done) and reports the
  host's address and gateway with every check-in. It does so when it starts and after each start
  of the proxy, not on a timer: a LAN address rarely changes while the host stays up.

## [0.2.21] - 2026-11-03

### Added
- **The updater image runs on arm64 too.** Every build publishes `linux/amd64` and `linux/arm64`
  under the same tags and one signature, so a probe on a Raspberry Pi 4 or 5 (64-bit OS) gets its
  sidecar. Nothing changes on x86: Docker picks the image for its platform.

## [0.2.20] - 2026-11-03

### Changed
- **A probe's sidecar reports new host tools at once.** It installs a probe update's host tools
  right after the update, but reported them only at its next round, up to five minutes later, so
  the Updates page showed them "updating" all that while. When it has just installed them it now
  checks in again straight away.
- **Faster rounds when Argus asks for them.** A probe's sidecar takes the `next` of Argus's
  check-in answer (held to 5 seconds..its interval): Argus asks for 15 seconds while someone has its
  Updates page open or an update waits for the sidecar, so a click there is taken within seconds.
  An older Argus never asks, and the interval stays as it was.

## [0.2.19] - 2026-10-27

### Changed
- **Every build takes Alpine's current packages.** The `apk upgrade` layer came from the build cache
  whenever its line and the base were unchanged, so a rebuild for an Alpine fix could ship the old
  packages (0.2.18 got them only because its base digest moved too). The Dockerfile now declares
  `APK_REFRESH` before that line and CI passes its run id, so the layer is built afresh every time.

## [0.2.18] - 2026-10-27

### Security
- **Rebuilt for Alpine's fixes.** The weekly scan found three packages in the image with HIGH
  advisories that the 3.24 branch has since fixed: curl and libcurl 8.22.0-r0 (CVE-2026-92392, a
  use-after-free on HTTP/2 uploads; fixed in 8.23.0-r0), brotli-libs 1.2.0-r1 (CVE-2026-111497, an
  out-of-bounds write in the decoder; fixed in 1.2.1-r0) and docker-cli 29.8.2-r1, whose Go runtime
  carried CVE-2026-111943 (x509 intermediate certificates) and CVE-2026-78669 (HTTP/2 SETTINGS
  flood), fixed in 29.9.2-r0. The build's `apk upgrade` takes them all; the base is also moved to
  the current `alpine:3.24` digest (3.24.3). Nothing else changes; the updater updates itself to
  this image as usual.

## [0.2.17] - 2026-10-23

### Added
- **The probe VM's host side is kept current from the probe image** (`lib/hosttools.sh`, probe-watch
  mode): after each probe update, and daily, the sidecar runs the probe image once against the
  host, as root and offline, and `install-host-tools.py` writes the OS reporter, the console menu
  and their units that changed; a path unit on the host reloads systemd. Only a probe VM gets it
  (`host-tools.json` in the proxy's data folder, written at image build, is the sign); the outcome
  rides the sidecar's check-in with Argus as `host_tools`. `ARGUS_HOST_PROBE_DIR` names the data
  folder's host path when the sidecar cannot read it from its own mounts.

## [0.2.16] - 2026-10-21

### Added
- **The core host's scripts and units are kept current from the Argus image** (`lib/hosttools.sh`,
  core mode): after each core update, and daily, the sidecar runs the core's image once with the
  host's `/usr/local/sbin` and `/etc/systemd/system` bound in and `/argus install-host-tools`
  writes the files that changed; a path unit on the host reloads systemd when a unit changed. Only a
  host set up as an Argus core (the reporter's `os-status.json` present) gets this; an image
  without the `io.argus.host-tools` label, or a host without systemd, is skipped and says so in
  `host-tools.json`. `ARGUS_HOST_UPDATE_DIR` names the shared dir's host path when the sidecar
  cannot read it from its own mounts.

### Changed
- **A pull request builds the image before it is merged** (`updater-image.yml`): without pushing,
  then the tools it carries are run once (cosign, docker-cli, curl, jq, the scripts parsed by the
  image's own sh), so a base-image or package bump that would break the build is seen on the pull
  request rather than on the push that publishes `:latest`. Pull requests run with a read-only
  token and no secrets; publishing stays on `main` and the `vX.Y.Z` tags.

## [0.2.15] - 2026-10-19

### Changed
- **Dependabot watches this repository** (`.github/dependabot.yml`): the Alpine base's digest in
  the Dockerfile and the workflow's action pins move with a reviewed pull request, as in the core
  repository. The core repository's weekly scan now reads this checkout too (misconfigurations,
  secrets); the image's root user is its one deliberate exception, listed in `.trivyignore` with
  the reason.
- **Alpine 3.24** (from 3.22): Dependabot's first bump, applied with the digest it proposed; the
  packages (curl, jq, docker-cli, ca-certificates) now come from the 3.24 branch and `apk upgrade`
  at build keeps taking its patches. The workflow's actions moved to their current majors in the
  same batch (Node 24 runtimes).

## [0.2.14] - 2026-10-19

### Security
- **The image takes Alpine's current patches at every build.** The weekly scan found curl and
  libcurl 8.14.1-r3 in the image with five HIGH advisories (CVE-2026-5773, CVE-2026-6276,
  CVE-2026-8286, CVE-2026-8927, CVE-2026-92392), all fixed in 8.14.1-r4, which the 3.22 branch
  already shipped: the image was simply not rebuilt since. The Dockerfile now runs `apk upgrade`
  before it adds its packages, so a rebuild patches the base's own packages too, not only the ones
  it installs. Nothing else changes; the updater updates itself to this image as usual.
- Alpine 3.22.6.

## [0.2.13] - 2026-10-17

### Security
- **Every image is verified against its build's signature before it runs.** After the pull and
  the digest check, the updater runs `cosign verify` on the pulled digest: the core image must
  have been signed by argus-core's build workflow, the probe image by argus-probe's, and the
  updater's own next image by this repository's. An image that someone pushed with a registry
  token rather than a build, or one with no signature, is refused with the reason shown on the
  Updates page, and the running container is left untouched. `ARGUS_VERIFY_SIGNATURES=0` keeps
  the digest check alone for a site with no route to Sigstore's public trust root;
  `ARGUS_SIGNING_IDENTITY` names the signer for a fork that builds its own images.
- **The updater image is signed** (Sigstore, keyless) by its build workflow, like the core and
  the probe images since core v0.8.13 and probe r31.
- The image moves from Alpine 3.20 (end of life since April 2026) to Alpine 3.22, pinned by
  digest; cosign is the official static binary, pinned by version and checksum.

### Notes
- The first update to this version is checked by digest only (the previous updater can't verify
  signatures); every update after it is verified. Probe images before r31 and core images before
  v0.8.13 carry no signature, so this updater refuses to move a container back to them.

## [0.2.12] - 2026-10-02

### Added
- An update of the sidecar itself reports every step to `updater-status.json` in the shared dir:
  picked up, pulling, the swap (the helper that recreates the sidecar now gets the shared dir and
  writes its own steps: recreating, verifying), and how it ended - done with the new version, or why
  it failed or rolled back. The core shows them while it runs and after, so a page reload no longer
  hides an update that is still going. A sidecar that is already on the newest image says so instead
  of swapping itself for nothing; one whose helper vanished without a word is settled on its next
  round (it runs the new image, or the swap didn't happen).
- A core update keeps all its steps in `status.json` (`steps`), not just the last message.

## [0.2.11] - 2026-10-02

### Added
- The `core` mode keeps the core host's collectors current. The core's Zabbix server is a host
  package, so the external checks it runs for the hosts it monitors (HTTP, TCP, SSH, UPS and the
  rest) never came with an Argus update: they stayed as setup installed them. Now, whenever the core's
  image changes, the sidecar runs that image once (as root, no network, only the host's
  `/usr/lib/zabbix/externalscripts` bound in) and it copies in the collectors that changed; again a
  day later, to put back a deleted or edited one, and ten minutes after a failure. The outcome goes to
  `collectors.json` in the shared dir and shows in the core's Settings. An Argus image from before
  this, or a host with no such folder, is skipped. `ARGUS_COLLECTORS_DIR` sets another folder.

## [0.2.10] - 2026-09-29

### Added
- A Docker `HEALTHCHECK` (`/app/healthcheck.sh`): healthy while the Docker Engine answers `/_ping` on
  the socket and, in the `core` and `probe-watch` modes, while the watch loop keeps going round. Each
  round writes a heartbeat with how long the next one may take (an update or a proxy recreate
  included, about half an hour of margin); a loop stuck past it is unhealthy. The one-shot
  `probe-recreate` mode checks the socket only. Every 30 s, unhealthy after 3 failures.

## [0.2.9] - 2026-09-29

### Added
- `probe-watch` restarts the proxy (Engine API restart, no recreate) when Argus answers a check-in
  with `restart_proxy`: the proxy reads its Zabbix process counts only at start, and Argus now sizes
  them from the probe's load. The sidecar advertises the ability (`restarts`); a proxy recreated in
  the same round already runs the new counts and is not restarted again.

## [0.2.8] - 2026-09-29

### Fixed
- The digest the core hands out was rejected as malformed by the shape check (a shell pattern that
  misbehaved), so every update in 0.2.7 fell back to "no digest handed out; applying unverified".
  The check is now a length + prefix + hex test; verified pulls log `verified: sha256:...`.

## [0.2.7] - 2026-09-29

### Security
- **Pulled images are verified against the digest the core handed out.** Tags stay tags (`latest`,
  `testing`, a version); the core now sends, with each tag, the digest it pointed to at hand-out
  time (probe check-in: `target_digest`, `update_digest`, `updater_update_digest`; core request:
  `digests` per tag; updater request: `digest`), and every mode compares the pulled image's
  repository digest against it before recreating anything. A mismatch is refused and logged, the
  container left untouched. The self-update helper image is pulled and verified the same way before
  it is run (it no longer uses `--pull always`). No digest (an older core, the registry unreachable
  at hand-out) means the tag is applied unverified, with a log line, as before.
- CI: actions pinned to commits, permissions granted per job, provenance and SBOM attestations on
  the image.

## [0.2.6] - 2026-09-28

### Security
- The probe-watch sidecar reads the proxy's `proxy.env` as data (one key at a time, each checked
  for shape) instead of sourcing it as shell. The file's values arrive from the network through
  another container, and this container holds the Docker socket: a crafted value used to run as
  root here.
- Every image tag the core hands out (fleet target, one-shot update, updater self-update) and every
  tag in a core update request is checked before it becomes an image reference; anything that isn't
  a plain tag is ignored with a log line.
- A plain-http check-in URL is refused unless `ARGUS_ALLOW_INSECURE_CHECKIN=true` (the sidecar's
  token would otherwise travel in clear).
- The shared update directory is handed to the core (uid 65532) and made `0750`, no longer
  world-writable: a request file there is an instruction to the socket holder, so other accounts on
  the host must not be able to drop one.

### Added
- A changelog (this file) that now feeds the GitHub Release notes.

### Changed
- Maintenance: test and documentation tidy-ups. No change to the updater's behaviour.

## [0.2.4] - 2026-09-15

### Fixed
- Recreating a container now keeps its network identity: static IP, MAC address, network aliases
  and hostname survive an image swap (they were dropped before).

### Added
- A regression test for the recreate config clone, run in CI before every image build.

### Changed
- Relicensed from MIT to AGPL-3.0; SPDX headers on all source files.

## [0.2.3] - 2026-09-02

### Fixed
- The updater identifies its own container reliably (via the mount table instead of the hostname),
  so it no longer targets the wrong container when self-updating.

## [0.2.2] - 2026-09-02

### Fixed
- The self-update helper is always started from a freshly pulled image.

## [0.2.1] - 2026-09-02

### Fixed
- Image pulls are retried, and the self-update helper's logs are kept for troubleshooting.

## [0.2.0] - 2026-09-02

### Added
- One multi-mode updater image for the core and the probes: `core` (file channel from the Argus
  settings page), `probe-watch` (socket-holding sidecar next to each probe, no compose needed) and
  `probe-recreate` (one-shot recreate primitive).
- The updater reports its own version and can update itself on request.

### Removed
- The old `probe-poll` mode, replaced by `probe-watch`.

## [0.1.0] - 2026-09-01

### Added
- First release: one-click core self-update. The sidecar holds the Docker socket so the core never
  does, pulls the new image, recreates the core with its existing config, verifies health and rolls
  back on failure.
- Switch release channel or pin a version from the Argus GUI; channel-preserving updates.
