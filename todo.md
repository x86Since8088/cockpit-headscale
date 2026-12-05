# cockpit-headscale - todo

Open work for this plugin. Update in the same PR as the change.

- [ ] The route catalogue in `hs-admin` (`CAT_IDS`, `cat_cidr`) is hardcoded
      example data; make it configurable from `.env` or a data file.
- [ ] `etcdefaults/*` still lists the libvirt stock default `192.168.122.0/24`.
- [ ] Tested against headscale 0.26.1 only.
