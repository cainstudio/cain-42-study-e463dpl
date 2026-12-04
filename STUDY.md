# e463-discovery-ledger-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Stopping is the bug: a discovery ledger finds several improvements at one budget.

| | |
|---|---|
| OMEGA seal | OMEGA-000000788 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T15:25:56Z |
| Merkle root | `a01d0377148b4d46de24a97c793a74bde5e68f852dd63bd6b950c31ba3a5e96b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DISCOVERY_LEDGER_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e463-discovery-ledger-2026-11-28/`.

## Contents

- `DPL_ACCEPTANCE_REGISTRY.json`
- `DPL_DEVIATIONS.json`
- `DPL_EXTERNAL_REVIEW_STATUS.json`
- `DPL_FINAL_REPORT.md`
- `DPL_LIMITATIONS.md`
- `DPL_MANIFEST.json`
- `DPL_NEXT_PLAN.md`
- `DPL_OMEGA_SEAL.json`
- `DPL_PREREGISTRATION.json`
- `DPL_PREREGISTRATION_FREEZE.json`
- `DPL_PUBKEY.pem`
- `DPL_PUBLIC_SUMMARY.md`
- `DPL_RUN_REPORT.json`
- `DPL_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_dpl_offline.py`
