# MediaMTX — FreeBSD amd64 builder

Small GitHub Actions cross-build of **official** [MediaMTX](https://github.com/bluenviron/mediamtx) releases for **FreeBSD 15 / OPNsense amd64**.

This repository contains **no MediaMTX fork or credentials**. The workflow checks out an official release tag, uses its declared Go toolchain, runs its checked upstream `go generate ./...` asset generation (including the embedded Web UI and hls.js), and cross-compiles with `GOOS=freebsd GOARCH=amd64 CGO_ENABLED=0`.

## Build

1. Open **Actions → Build MediaMTX for FreeBSD amd64**.
2. Select **Run workflow**, with e.g. `v1.23.0`.
3. When the run is successful, download the **mediamtx-freebsd-amd64-…** artifact.
4. The artifact includes a `.tar.gz` containing the executable, sample config, license and per-file SHA256 checksums, plus a checksum of the tarball.

Commits to the workflow file also start a build of v1.23.0.

## Safe OPNsense deployment

**Test at home first.** Do not overwrite the remote executable until tested and checksums match. This build is **not** an OPNsense package; `pkg` will still report the installed version.

On **both** firewalls, check `freebsd-version -ku`, `uname -m`, `command -v mediamtx`, and `service mediamtx status`; FreeBSD ABI, architecture, config, and service setup must be compatible.

Extract in a temporary directory, verify the supplied `SHA256SUMS`, then validate the live configuration with the new executable:

```sh
sha256 -c SHA256SUMS
./mediamtx --version
./mediamtx --validate-conf /usr/local/etc/mediamtx.yml
```

The `sha256 -c` syntax may vary by FreeBSD version. As a portable alternative, compare `sha256 mediamtx` with the entry in `SHA256SUMS`.

**Never overwrite `/usr/local/etc/mediamtx.yml` with the sample file.** Keep a copy of the old executable for rollback and do a brief test restart on the home machine first. For the remote machine, use a timed **out-of-band rollback** that restores the prior executable if the service fails health checks. Merely checking that a process started is not enough: test publisher, player, and API access.

If you manually replace a package-managed binary, a future `pkg upgrade` can overwrite it; maintain a deployment record and upgrade strategy.

## Security / provenance

The workflow downloads only official upstream tags and uses their own SHA256-checked asset generators. A tag name alone is not immutable; for higher assurance pin a verified upstream Git commit SHA or verify the upstream tag signature. Review upstream releases before building. GitHub artifacts are retained for 30 days.

This is a convenience binary builder, **not an automatic production deployment**. Nothing in this workflow accesses or changes your firewalls.
