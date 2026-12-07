# capture

Looking at frames: Wireshark, GSMTAP, the multiframe matrix.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: Wireshark, dumpcap.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/capture`), `make deb`, the PPA.

## Files (6)

| file | from osmo-operator |
|---|---|
| `operateur/run_modules/75-gsmtap.sh` | same path |
| `operateur/tools/gsm_sniff.py` | same path |
| `startup_scripts/12-pcap-softsim.sh` | same path |
| `tools/matrix.sh` | same path |
| `tools/osmo-ts-probe.py` | same path |
| `tools/osmo-wireshark-root.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
