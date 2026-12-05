# Changelog

## 1.1.2 - 2026-12-04

Documentation and generic-example fixes.

- README: licence line now says GPL-3.0, matching `LICENSE`. New Quick start
  covers installing headscale from the upstream `.deb` as well as the snap, and
  documents the `.env` keys `HEADSCALE_BIN`, `HEADSCALE_CONFIG` and
  `HEADSCALE_UNIT` with the values for each packaging.
- Shipped example policies (`etcdefaults/`) and one `hs-admin` note no longer carry the original author's hosts, LAN prefixes or user
  name; they use documentation prefixes (`192.0.2.0/24`, `198.51.100.0/24`,
  `203.0.113.0/24`) and `admin@`. Edit them for your site.
- The `hs-admin` route catalogue is now site data: `HS_ROUTE_CATALOG=id=CIDR,...` in
  `.env` (strictly parsed; bad entries skipped with a warning; empty = no named
  destinations). Existing installs keep their `.env` on redeploy, so add the key
  there to keep a custom catalogue.

## 1.1.1 - 2026-09-07

Install classification is now decided by LAYOUT, not by a development-root path
prefix, and this plugin was deployed to its real install path on edt1.

- `install.sh` decides dev vs deployed by asking whether its own directory is
  what a sibling `payload` symlink resolves to. The old test compared `$SRC`
  against a hardcoded development root and got a checkout sitting ANYWHERE ELSE
  wrong: such a checkout classified itself `deployed`, so it skipped the
  group-writable warning, wrote INSTALL_KIND=deployed for a host that was not
  self-sustaining, and dropped "the checkout is not touched" from
  `--uninstall`. Reproduced before the change and confirmed fixed after.
- Because that literal is gone, pre-flight check 9 now scans `install.sh`
  itself. The carve-out that exempted it is removed. Both of the check's own
  patterns are split so the scanner cannot match itself; the string it searches
  for is unchanged, so nothing is weakened.
- `owned_by_us` recognises a dev link by `$SRC` rather than by "anywhere
  under the development root", which is tighter: it no longer adopts a link
  belonging to a different checkout of the same project.
- The uninstall notice and the dev warning ask the LINK TARGET's layout, so
  they stay correct when the deployed installer tears down links a dev install
  made.
- Same positive self-sustaining assertion as cockpit-wireguard, including the
  FHS-prefix rule that keeps this project's `ExecStart=/bin/sh -c` unit legal.
- hs-admin and hs-policy are installed by the installer that declares them.
A recursive grep of the deployed tree for the development root or the retired
checkout path now returns nothing at all.
