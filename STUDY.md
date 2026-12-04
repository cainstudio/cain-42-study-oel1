# e481-oel-open-ended-lineage-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Open-ended lineage: exchange completes a capability neither lineage can invent alone.

| | |
|---|---|
| OMEGA seal | OMEGA-000001007 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T10:33:05Z |
| Merkle root | `ffb7d4c0d05c249c903c194a31e643fad6bb734040955c601a7dcc341c20dd31` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **OPEN_ENDED_LINEAGE_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e481-oel-open-ended-lineage-2026-11-30/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `OEL_DEVIATIONS.json`
- `OEL_ENGINE_FREEZE.json`
- `OEL_FINAL_REPORT.md`
- `OEL_LIMITATIONS.md`
- `OEL_MEMORY_PUBKEY.hex`
- `OEL_PREREGISTRATION.json`
- `OEL_RUN_REPORT.json`
- `OEL_RUN_REPORT.v1.json`
- `SALTS.revealed.json`
- `entries/salt1_COEVO.json`
- `entries/salt1_FROZEN.json`
- `entries/salt1_GEN.json`
- `entries/salt1_OEL.json`
- `entries/salt1_PROC.json`
- `entries/salt2_COEVO.json`
- `entries/salt2_FROZEN.json`
- `entries/salt2_GEN.json`
- `entries/salt2_OEL.json`
- `entries/salt2_PROC.json`
- `verify_oel_offline.py`
