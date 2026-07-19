# Upload checklist — OSF (data) + GitHub (code) + PsyArXiv (preprint)

Ordered so each step has what it needs from the step before. The one hard dependency: the OSF DOI
must exist before you export the final manuscript PDF, because the PDF cites it.

Roles:
- OSF   = data storage + the DOI you cite + the hub PsyArXiv attaches to.
- GitHub = task (experiment harness) + analysis code + lightweight data + docs.
- Zenodo = optional; a versioned DOI for the code (skip if you want a single DOI).
- PsyArXiv = the manuscript PDF; gets its own preprint DOI.

---

## Phase 1 — Finalize the two bundles (mostly done)
1. GitHub bundle = the `release/` folder: `task/`, `code/`, `data/`, `docs/`, `README.md`,
   `LICENSE` (MIT), `LICENSE-data.md` (CC-BY-4.0), `CITATION.cff`, `.gitignore`, `.zenodo.json`.
2. OSF data bundle = the large files listed in `DATA_DEPOSIT_MANIFEST.md`: raw session logs
   (main / supplemental / counterbalanced), `PACA_Dataset.xlsx`, the trace-audit package, and the
   prompt texts + Proteus implementation.
3. Final scrub: confirm no API keys or personal data in any published file. (The harness reads the
   key from an environment variable; nothing is hardcoded.)

## Phase 2 — GitHub (code)
4. Create a public repo; push the contents of `release/`.
5. Publish a release tagged `v1.0.0`.
6. (Optional) In Zenodo, connect your GitHub account, toggle the repo on, and re-publish the release
   so Zenodo archives it and mints the code DOI. `.zenodo.json` fills the metadata. Cite the
   **concept DOI** (always points to the latest version).

## Phase 3 — OSF (data + hub, and the cited DOI)
7. Create an OSF project. Title it to match the paper; add a short description and, if you like, a
   wiki/README pointing to the GitHub repo and the preprint.
8. Set the project license to CC-BY-4.0.
9. Upload the OSF data bundle (Phase 1, step 2) into OSF Storage. ~125 MB, well within limits.
10. Link the GitHub repo: project Add-ons -> GitHub, so the code appears inside the project.
11. Make the project **public**, then create its DOI (project Settings -> "Create DOI"). This DOI is
    what the manuscript cites; it persists even as you keep editing files.

## Phase 4 — Manuscript (needs the OSF DOI from step 11)
12. Insert the OSF DOI (and the GitHub URL / optional Zenodo code DOI) into the
    data-and-code-availability statement using the wording in `DATA_AVAILABILITY.md`.
13. Export the final PDF from Word (for pagination control).

## Phase 5 — PsyArXiv (preprint)
14. psyarxiv.com -> "Add a preprint." Upload the PDF.
15. Link the OSF project as the supplemental/associated project.
16. Fill metadata from `PSYARXIV_METADATA.md` (title, abstract, keywords, subject tags, CC-BY-4.0).
17. Submit. It's public after moderation (24-72 h) and gets its own preprint DOI.

## Phase 6 — Cross-link (after the preprint DOI exists)
18. Add the PsyArXiv preprint DOI to the OSF project description and the GitHub `README.md`
    (and the Zenodo record, if used).

---

## What I can hand you ready-to-go
- `release/` (GitHub bundle) is assembled and the scripts run from it.
- `DATA_DEPOSIT_MANIFEST.md` lists exactly what to upload to OSF; I can also build a single zip.
- `DATA_AVAILABILITY.md` has the paste-in statement (just drop in the DOIs).
- `PSYARXIV_METADATA.md` has the title/abstract/keywords/tags to paste into the submission form.

## What only you can do (web UIs / accounts)
- Create the GitHub repo, OSF project, and PsyArXiv submission; mint the OSF DOI; connect Zenodo.
- Send me the OSF DOI (and GitHub URL / Zenodo DOI) and I'll finalize the manuscript PDF.
