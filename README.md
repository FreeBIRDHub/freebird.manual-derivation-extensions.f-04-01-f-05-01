# freebird.manual-derivation-extensions.f-04-01-f-05-01

SM Cubes 2.0 module, published in v1.3.0.

The accounting classification of a short position, for the F 04.01 / F 05.01 ECB report root [freebird.report-release.finrep-f-04-01-f-05-01](https://github.com/FreeBIRDHub/freebird.report-release.finrep-f-04-01-f-05-01).

Both derivation configs disable the release's `R_DER_SHRT_PSTN_ACCNTNG_CLSSFCTN`, and the base config's own notes column says why: it gives a short position the asset classifications 2 and 3 where FINREP's cells select the liability ones 23 and 33. `freebird.workspace.finrep-all` supplies the corrected logic as a manual derivation, which the merger always includes regardless of the config. This module carries that one derivation so a root that does not pin the FINREP-wide module still receives it.

## Provenance

The derivation file is copied byte for byte from [freebird.manual-derivation-extensions.finrep](https://github.com/FreeBIRDHub/freebird.manual-derivation-extensions.finrep) at `v1.0.0`; `module.json` records its SHA-256. That module's `logical_transformation_rule.csv` (245 rows) and `routine.csv` (7,723 rows) are deliberately omitted: they are FINREP-wide and their routines name cells of F_01_01, F_01_02, F_08_01, F_13_03_1 and F_20_01, which the root does not contain. The generated code therefore matches finrep-all's; the SMCubes metadata does not record the replacement rule.
