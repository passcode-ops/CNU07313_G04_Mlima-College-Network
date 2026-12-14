# CNU07313 Group 04: Mlima College Network Documentation

Group assignment for CNU07313. The package documents a small fictional campus network (Mlima College) from scratch,
keeps the documents correct through one planned change (CHG-0003, Computer Lab D), and audits it for drift.
All data is fictional. No real passwords, keys or SNMP strings are stored: placeholders such as `<ENABLE_SECRET>` are used.

Author: Meshack F. Kimaro (single-person submission; one student holds all five group roles).

## Folder layout

| Folder | Contents | Assignment task |
|---|---|---|
| `Part-A-Network-Drawings/` | A1 logical topology, A2 physical topology, A3 site plan, WAN diagram, floor plans and riser (8 sheets), A5 drawing procedure | Part A |
| `Part-B-Equipment-Documentation/` | Equipment workbook (inventory, patch schedule, labelling, room data, rack elevation, fault drill), B3 room layouts (MDF and IDF-T1, planning and as-built), B4 rack elevations | Part B |
| `Part-C-Configuration/records/` | C2 golden baseline and configuration records, C4 IPAM, C5 performance baseline, C6 secrets statement, C7 change classification, C8 change log and comparison | Part C |
| `Part-C-Configuration/evidence/` | Screenshots and logs: C1 running vs startup configuration, D3 implementation evidence | C1, D3 |
| `Part-C-Configuration/packet-tracer/` | Packet Tracer files (before and after CHG-0003). Not in Git (they contain password hashes); included in the submission ZIP | C1, D3 |
| `configs/` | Device configurations, secrets replaced by placeholders | C3 |
| `Part-D-Change-and-Audit/` | D1 RFC with method of procedure, D2 CAB minutes, D3 implementation record and review, D4 records update register, config diff, D5 drift audit | Part D |
| `Part-D-Change-and-Audit/D4-before-versions/` | The version 1.0 files from before CHG-0003 (the after versions are in the Part folders) | D4 |
| `Part-E-Presentation/` | Presentation | Part E |

## File names and revisions

`CNU07313_G04_<item>_v<revision>.<ext>`, for example `CNU07313_G04_A1-LogicalTopology_v1.1.drawio`.
Every document carries a revision number and a revision-history line quoting the change ID.
The live folders hold the latest revision only. Earlier revisions of the documents changed by CHG-0003 are in
`Part-D-Change-and-Audit/D4-before-versions/`, and the full history is in Git.

## Change records

| Change ID | What | Class |
|---|---|---|
| CHG-0001 | Initial build and golden baseline v1.0 | Normal (initial build) |
| CHG-0002 | Staff PC port into VLAN 10 | Standard |
| CHG-0003 | Computer Lab D: switch MLIMA-ASW-05, VLAN 50 | Normal |
| CHG-0004 | Restore MLIMA-FW-01 after loss of configuration | Emergency (scenario) |
| CHG-0005 | Correct the drift found in the D5 audit | To be classified |

## Git tags

| Tag | Meaning |
|---|---|
| `v1.0-baseline` | Documents at the initial baseline |
| `pre-CHG-0003` | State before the Lab D change |
| `post-CHG-0003` | State after the Lab D change |

Compare the configurations before and after the change:
`git diff pre-CHG-0003 post-CHG-0003 -- configs/`

## Key design values

- VLANs: 10 Administration, 20 Students, 30 Servers, 40 Wi-Fi, 50 Lab D (CHG-0003), 99 Management
- Addressing: 10.10.x.0 per VLAN (see the C4 IPAM), firewall links 10.10.100.0/30 and 10.10.101.0/30, ISP link 198.51.100.0/30
- ISP circuit: MLIMA-ISP-100M-01, 100 Mbps
- Core: MLIMA-CORE-01. Access switches: MLIMA-ASW-01 to MLIMA-ASW-05

## Secrets

No real secrets are kept in this repository. See `Part-C-Configuration/records/` (C6 secrets statement).
Before submission the repository is checked with:

```
grep -rnEI '\$[0-9]+\$|(enable (secret|password)|username .* (secret|password)|snmp-server community|key-string|wpa-psk( ascii| hex)?) +[^< ]' configs/ Part-C-Configuration/records/
```

It must print nothing.
