# Welcome!

<img width="1024" height="564" alt="CNDI Banner" src="https://github.com/user-attachments/assets/41cbe31a-8f81-4a3c-b24f-849a3d0f0fd1" />

## About Me

<img width="420" height="463" alt="image_878fc3ff-e1ba-4671-9b08-447c28b334dd20260519_141528" src="https://github.com/user-attachments/assets/8a8d406b-600d-4a87-aa02-5c8ac72ac8ba" />


## Repo


<img width="515" height="594" alt="chrome_qrcode_1779192890520" src="https://github.com/user-attachments/assets/d9c38e14-768d-47ee-a551-a356015a70eb" />


**Repository:** [https://tinyurl.com/k8s-cbo](https://github.com/rfashwall/cluster-backup-operator)

---

## What you will build

A Kubernetes Operator in Go that automates backup and restore of cluster resources to MinIO S3. You will implement Custom Resource Definitions, reconciliation loops, and MinIO integration — from scratch.

## Workshop pages

| # | Topic | Time |
|---|-------|------|
| [01 — Intro & Agenda](01‐-Intro) | Goals, prerequisites, agenda | 5 min |
| [02 — Environment Setup](02‐-Setting-Up-Environment) | Kind, Docker, MinIO, Operator SDK | ~25 min |
| [03 — Kubernetes & Operators](03‐-Kubernetes-and-Operators-Fundamentals) | Cluster architecture, CRDs, reconciliation | ~30 min |
| [04 — First Operator](04‐-Building-Our-First-Kubernetes-Operator) | Scaffold, first controller, run locally | ~30 min |
| [05 — Backup Controller](05‐-Backup-Controller) | Real backup logic, MinIO upload | ~45 min |
| [06 — Restore Controller](06‐-Restore-Controller) | Download & apply backup, restore CR | ~30 min |
| [07 — Enhancements & Wrap-up](07‐-Enhancements-&-Final-thoughts) | Secrets, scheduling, next steps | ~20 min |

## Fell behind?

Use the checkpoint branches to catch up:

```bash
git checkout 01-implement-backup-controller       # backup controller done
git checkout 02-implement-restore-controller-new  # restore controller done
git checkout final                                # full solution with tests
```