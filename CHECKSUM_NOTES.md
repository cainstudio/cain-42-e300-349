# Checksum notes

Checked 16 December 2026 at commit `05f49b0`, as part of an internal check of every checksum list in the public CAIN-42 repositories.

Some checksum lists here name files that are not in this repository, or whose contents differ from the listed checksum. The lists and the files have been left exactly as they were. This note only records the differences.

| | Entries |
|---|---:|
| Entries in all checksum lists | 5,015 |
| Present here, but different from the listed checksum | 11 |
| Not in this repository; identical copy in another public CAIN-42 repository | 93 |
| Not in any public CAIN-42 repository | 0 |

## Files that differ from the listed checksum

Each of these files has only one version in this repository's public history. The difference was therefore already there when the file was first published here.

| List | File | Listed | Published | What was found |
|---|---|---|---|---|
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_ACCEPTANCE_REGISTRY.json` | `44dcb4436607` | `b45114d19d18` | The listed version is in this repository at `e331/E331_ACCEPTANCE_REGISTRY.json`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_FINAL_REPORT.md` | `33f9d8ed7a40` | `1b6276c8e7b2` | The listed version is in this repository at `e331/E331_FINAL_REPORT.md`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_LIMITATIONS.md` | `d84c10d95cd0` | `d699469281c8` | The listed version is in this repository at `e331/E331_LIMITATIONS.md`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_NEXT_PLAN.md` | `263df8c809fb` | `e0c8cdfe0cd3` | The listed version is in this repository at `e331/E331_NEXT_PLAN.md`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_PREREGISTRATION.json` | `38a168e1975d` | `181d4fd97753` | The listed version is in this repository at `e331/E331_PREREGISTRATION.json`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_PREREGISTRATION_FREEZE.json` | `ff68984c51ae` | `4868d5bb4ba2` | The listed version is in this repository at `e331/E331_PREREGISTRATION_FREEZE.json`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_PUBLIC_SUMMARY.md` | `63d2d6b34759` | `5942e28b4292` | The listed version is in this repository at `e331/E331_PUBLIC_SUMMARY.md`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/E331_RUN_REPORT.json` | `1653e198d374` | `2924dd7c78aa` | The listed version is in this repository at `e331/E331_RUN_REPORT.json`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/checkpoints/claim_chain.json` | `1e43847efa71` | `a4502654ba51` | The listed version is in this repository at `e331/bundle/checkpoints/claim_chain.json`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/checkpoints/claim_chain.jsonl` | `43010ca56d6a` | `f9ed30cfa6ce` | The listed version is in this repository at `e331/bundle/checkpoints/claim_chain.jsonl`. |
| `e331t/E331_EVIDENCE_MANIFEST.json` | `e331t/verify_e331_offline.py` | `159e8a554d2f` | `5c5a78a33104` | The listed version is in this repository at `e331/bundle/verify_e331_offline.py`. |

The folder `e331t` mixes two different experiments that share the same number. The checksum list belongs to one, and the differing files belong to the other. Do not use that list to check those files.

## Listed files that are not here

| List | Copy in another public repository | No public copy |
|---|---:|---:|
| `e331r/E331R_EVIDENCE_MANIFEST.json` | 27 | 0 |
| `e331r/bundle/E331R_MANIFEST.json` | 27 | 0 |
| `e331r/bundle/MANIFEST.json` | 27 | 0 |
| `e343g/E343G_EVIDENCE_MANIFEST.json` | 1 | 0 |
| `e343g/bundle/E343G_MANIFEST.json` | 1 | 0 |
| `e343g/bundle/MANIFEST.json` | 1 | 0 |
| `e344p/E344P_EVIDENCE_MANIFEST.json` | 1 | 0 |
| `e344p/bundle/E344P_MANIFEST.json` | 1 | 0 |
| `e344p/bundle/MANIFEST.json` | 1 | 0 |
| `e345r/E345R_EVIDENCE_MANIFEST.json` | 1 | 0 |
| `e345r/bundle/E345R_MANIFEST.json` | 1 | 0 |
| `e345r/bundle/MANIFEST.json` | 1 | 0 |
| `e346l/E346L_EVIDENCE_MANIFEST.json` | 1 | 0 |
| `e346l/bundle/E346L_MANIFEST.json` | 1 | 0 |
| `e346l/bundle/MANIFEST.json` | 1 | 0 |

Every entry, with its full checksum and the location of any public copy, is in [`CHECKSUM_GAPS.csv`](CHECKSUM_GAPS.csv).

## Limits of this check

It compares checksums only. It does not test whether any result is correct, and archives such as `.zip` files were not opened. The private archive was searched by file name, so a renamed copy could have been missed. It was run by the project itself and is not an external review.
