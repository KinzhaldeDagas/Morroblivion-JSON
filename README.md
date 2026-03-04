<div align="center">

# The Elder Scrolls Renewal: Morroblivion JSON

**Morroblivion ESM — “Full JSON Source” (diff-friendly TES4 record data for structured collaboration)**

![Last Commit](https://img.shields.io/github/last-commit/KinzhaldeDagas/Morroblivion-JSON)
![Repo Size](https://img.shields.io/github/repo-size/KinzhaldeDagas/Morroblivion-JSON)
![Issues](https://img.shields.io/github/issues/KinzhaldeDagas/Morroblivion-JSON)
![Stars](https://img.shields.io/github/stars/KinzhaldeDagas/Morroblivion-JSON?style=flat)
![License](https://img.shields.io/github/license/KinzhaldeDagas/Morroblivion-JSON)

</div>

---

## Executive Summary

This repository is a **source-controlled JSON representation of Morroblivion’s TES4 plugin data**. In practical terms, it turns the Morroblivion ESM into **reviewable, mergeable, and auditable** JSON artifacts so the community can iterate with fewer binary-conflict headaches and better change visibility.

---

## What is Morroblivion?

**Morroblivion** is a community project that **recreates *The Elder Scrolls III: Morrowind (GOTY)* inside *The Elder Scrolls IV: Oblivion***—bringing quests, creatures, items, and systems forward into the Oblivion engine while aiming to preserve the original gameplay experience. It also targets compatibility pathways for classic Morrowind-era mod content (e.g., large-scale projects such as Tamriel Rebuilt) where feasible.

**Requirements / compliance posture (high level):**
- You’re expected to **own legal copies of both Morrowind and Oblivion**.
- Modern distribution typically relies on an **installer workflow that validates ownership** rather than bundling restricted assets.

---

## Why JSON?

Binary plugins (.esm/.esp) are great for the engine, but not great for **collaboration at scale**. JSON unlocks:
- **Diff-first workflows** (PR review that actually shows what changed)
- **Deterministic governance** (repeatable transformations + validation)
- **Lower merge friction** (record-level conflict isolation)
- **Automation hooks** (linting, normalization, schema evolution)

---

## Repository Contents (at a glance)

Typical layout follows TES4 record groupings (examples):
- `ACTI/`, `ALCH/`, `ARMO/`, `CELL/`, `DIAL/`, `NPC_/`, `QUST/`, `WRLD/`, etc.
- JSON files are stored in a way that supports **record-level tracking** for targeted review and patching.

> If you’re looking for “where do I edit X?”, start in the folder matching the record type (e.g., quests → `QUST/`, dialogue → `DIAL/`, worldspaces → `WRLD/`, cells → `CELL/`).

---

## Micro-History (Morroblivion lineage snapshot)

A short timeline pulled from the community history record:

- **2007-06-27** — Early public evidence of the **conversion tooling lineage** credited to *Galadrielle* (foundational enabler for the project’s feasibility).
- **2008-02-04** — Community notes a takedown/ban event on major forums/sites during early development amid **licensing/asset concerns**.
- **2008-05-22** — **Morroblivion.com founded** as a consolidation point for the community and development coordination.
- **2010-09-13 (v001)** — Early post-conversion cleanup phase focused on making the converted file workable in the Construction Set and improving baseline playability.
- **2010-09-19 (v002)** and onward — Iterative releases expand playability and content stabilization as the project matures.

---

## Project Positioning

This repo is best treated as:
- A **single source of truth** for Morroblivion’s **structured plugin state**
- A **collaboration layer** for maintainers/contributors working on quests, dialogue, leveled lists, worldspace data, and systemic fixes
- A foundation for **tooling** (export/import pipelines, validation, CI gates)

---

## Contributing

Operational workflow (recommended):
1. Create a branch.
2. Make focused, record-scoped edits (keep changeset blast-radius tight).
3. Submit a PR with:
   - What changed (records + intent)
   - Risk assessment (quests/dialogue/worldspace impacts)
   - Validation notes (how you sanity-checked)

---

## Credits (high-level)

Respect to the broader Morroblivion community—especially:
- **Galadrielle** (conversion tooling lineage)
- **David Budreck** (major structured contribution summaries and long-run stabilization work, per community history)
- The Morroblivion site/community maintainers and contributors across releases

---

## Legal / Disclaimer

- This project is **not affiliated with Bethesda Softworks**.
- Morroblivion usage is predicated on **legitimate ownership** of required titles and adherence to the ecosystem’s installer/validation expectations.
- Treat this repository as **tooling + data governance infrastructure** for mod development and maintenance.

---
