# Demo and evaluation

Use synthetic evidence only. No real student telemetry.

| Scenario | Expected behavior |
|---|---|
| Genuine session | Valid evidence record after policy checks |
| Padded session | Inconsistency surfaced with reasons |
| Scripted/fabricated session | Suspicious signals and review escalation |
| Uncertain evidence | Human review instead of automatic rejection |
| Edited signed record | Signature verification fails |
| Blind employer review | Name and institution remain hidden |
| Authorized disclosure | Only named recipient sees approved fields |
| Revoked/expired grant | Subsequent access denied |

Measure reviewer verification time (target under 60 seconds), detection precision/recall on labeled synthetic fixtures, false-positive rate, disclosed field count and signature test outcomes. Report sample size and limitations. These are planned tests and targets, not achieved results.
