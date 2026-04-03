# Grading Methodology (v2)

## Overview

The scanner starts at 100 points and deducts based on findings. Version 2 introduced **per-tool normalization** and **severity caps** to fix a bias where large servers scored F purely from accumulated low-severity findings.

## Per-Finding Deductions

| Severity | Base Deduction | Normalization | Cap |
|----------|---------------|---------------|-----|
| CRITICAL | -25 | Absolute | Uncapped |
| HIGH | -15 | Absolute | -45 max |
| MEDIUM | -8 | Divided by sqrt(tool count) | -25 max |
| LOW | -3 | Divided by sqrt(tool count) | -15 max |
| INFO | 0 | — | — |

## Why Normalize?

Many findings fire once per tool. A server with 50 tools that's missing `maxLength` on every input gets 50 LOW findings — the same issue repeated 50 times. Under v1, that was 50 × 3 = 150 points deducted = score 0. Under v2, the LOWs are normalized by `sqrt(50) ≈ 7.07` and capped at -15, so the same server scores ~85.

CRITICALs and HIGHs are **not normalized** because they represent real vulnerabilities regardless of server size. A server with 2 CRITICALs should score poorly whether it has 3 tools or 50.

## Letter Grades

| Grade | Score | Meaning |
|-------|-------|---------|
| A | 90-100 | Excellent security posture |
| B | 75-89 | Good — minor issues |
| C | 60-74 | Acceptable — needs improvement |
| D | 40-59 | Poor — significant risks |
| F | 0-39 | Failing — critical vulnerabilities |

## Examples

| Scenario | Tools | Findings | Score | Grade |
|----------|-------|----------|-------|-------|
| Clean server | 5 | 0 | 100 | A |
| 1 CRITICAL | 3 | 1 CRIT | 75 | B |
| DeFi wallet | 5 | 4 CRIT | 0 | F |
| Large, only LOWs | 50 | 50 LOW | 85 | B |
| Mixed low-severity | 30 | 20 LOW + 10 MED | 74 | C |
| 2 CRITs buried in LOWs | 50 | 2 CRIT + 30 LOW | 37 | F |
| All MEDIUMs | 10 | 10 MED | 75 | B |

## v1 vs v2 Impact

Rescoring all 15,983 servers:
- **2,551 servers upgraded** (all moved up, none moved down)
- **1,039 servers moved out of F**
- Average score increase: +4.2 points
- F grades: 2,371 → 1,332

The change was motivated by [community feedback](https://www.reddit.com/r/cybersecurity/) pointing out that cumulative deductions disproportionately punished large servers even without critical findings.
