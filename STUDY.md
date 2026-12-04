# e271-active-identification-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000227 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:40:09Z |
| Merkle root | `c6c1699dfcbf0ea9e5117f9155e26714b5413c87b004299ddb8ae7674fa02484` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e271-active-identification-2026-11-25/`.

## Contents

- `E271_ACCEPTANCE_REGISTRY.json`
- `E271_EXTERNAL_REVIEW_STATUS.json`
- `E271_FINAL_REPORT.md`
- `E271_LIMITATIONS.md`
- `E271_MANIFEST.json`
- `E271_NEXT_RESEARCH_PLAN.md`
- `E271_OMEGA_SEAL.json`
- `E271_PREREGISTRATION.json`
- `E271_PREREGISTRATION_FREEZE.json`
- `E271_PUBLIC_SUMMARY.md`
- `E271_RUN_REPORT.json`
- `E271_SALT_REVEALED.json`
- `E271_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e271_offline.py`
