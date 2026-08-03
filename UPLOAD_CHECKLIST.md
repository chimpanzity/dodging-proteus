# Upload checklist — preprint now, code archive before journal submission

Two stages. **Stage A** gets the preprint public on IUScholarWorks with the data and code that
already exist. **Stage B** adds the Zenodo code archive before submitting to *Behavior Research
Methods*, where a reviewer is the person who actually cares about a version-pinned snapshot.

One artifact per home, each with its own DOI, all cross-linked. Do not deposit the same artifact
twice: two DOIs for one object splits citations and creates a versioning problem the first time you
fix a typo in one copy.

Roles:
- **OSF** — data: raw session corpus, compiled workbook, trace-audit package. Supplies the DOI the
  manuscript cites. Already live: https://doi.org/10.17605/OSF.IO/FM8SP
- **GitHub** — code: experiment harness, analysis and verification scripts, lightweight trial-level
  data, docs. Where people will actually read the code.
- **IUScholarWorks** — the manuscript PDF, with its own DOI. Institutional repository, so you
  deposit as an IU affiliate rather than passing a topical-scope review.
- **Zenodo** (Stage B) — a frozen, citable snapshot of the GitHub repo. GitHub alone is not
  archival: a repo can be force-pushed, renamed, or deleted, so a bare GitHub URL does not guarantee
  a reader sees the code the paper describes.

Nothing in Stage A depends on Zenodo. The OSF DOI already exists, which was the only hard
dependency, so the chain is unblocked.

---

# STAGE A — Get the preprint up

Text decisions are settled: the abstract keeps its current wording, and the data-availability
statement now reads "openly **available**" rather than "archived". Both are already in the .docx.

## Phase 1 — Manuscript ✅ DONE
`release/manuscript/Martin_DodgingProteus_Preprint_2026-08.pdf` is the deposit file. Verified:
25 pages, Word for Microsoft 365 export, correct Title metadata, tagged for accessibility, Times
New Roman / Courier New fully embedded, 11 working hyperlinks (ORCID, OSF DOI, GitHub, 8 reference
DOIs), zero em dashes, figures at ~200 dpi (checked against a 300 dpi render at 8x magnification —
indistinguishable).

Do not rename this file after deposit: the filename becomes part of the download URL.

## Phase 2 — GitHub (code)
1. Push the contents of `release/`. Confirm no API keys or personal data in any published file —
   the harness reads its key from an environment variable and nothing is hardcoded.

   ```
   git add -A
   git commit -m "Retarget deposit to IUScholarWorks; add August 2026 manuscript"
   git push
   ```

2. Publish a release tagged `v1.0.0`. This is your citable code state until Zenodo exists.

## Phase 3 — IUScholarWorks (manuscript)
3. Deposit at https://scholarworks.iu.edu using `IUSCHOLARWORKS_METADATA.md`. Item type: Preprint.
4. **Request a DOI.** Every deposit gets a persistent handle, but the DOI is what you cite and what
   other repositories resolve. If the form has no obvious option, email iusw@indiana.edu after
   submitting.
5. Enter the OSF data DOI and the GitHub URL as related identifiers. Leave the code-archive slot
   empty rather than promising a Zenodo record that does not exist yet; you can add it later.

## Phase 4 — Cross-link what exists
6. Fill the manuscript DOI everywhere. All unminted identifiers are a single greppable token:

    ```
    grep -rn -- '-DOI\]' release/
    ```

    `[IUSW-DOI]` — the IUScholarWorks manuscript DOI (fill now)
    `[ZENODO-CODE-DOI]` — the Zenodo code-archive DOI (Stage B)

7. Files holding `[IUSW-DOI]`: `README.md`, `OSF_PROJECT_TEXT.md`, `CITATION.cff`,
    `IUSCHOLARWORKS_METADATA.md`.
8. Add the manuscript DOI to the OSF project description, so data and paper point at each other.

---

# STAGE B — Before submitting to Behavior Research Methods

## Phase 5 — Zenodo (code archive)
9. In Zenodo, connect your GitHub account, toggle the repo on, then re-publish the release so Zenodo
    archives it and mints the code DOI. `.zenodo.json` supplies the metadata. Roughly ten minutes.
10. Cite the **concept DOI**, which always resolves to the latest version, rather than the
    version-specific DOI.
11. Note this is effectively one-way: a Zenodo record can be withdrawn, but the DOI and a landing
    page persist.

## Phase 6 — Propagate the code DOI
12. Fill `[ZENODO-CODE-DOI]` in `DATA_AVAILABILITY.md`, `README.md`, `OSF_PROJECT_TEXT.md`
    (uncomment the line), and `IUSCHOLARWORKS_METADATA.md`.
13. Update the manuscript's data-availability statement to the journal wording in
    `DATA_AVAILABILITY.md`, which adds the "archived at Zenodo" clause. This is also when "openly
    archived" becomes literally true, if you left it in at Phase 1.
14. Add the code DOI to the IUScholarWorks record and the OSF project as related identifiers.

---

## Status
- OSF data DOI: **live** — https://doi.org/10.17605/OSF.IO/FM8SP
- GitHub repo: **live** — https://github.com/chimpanzity/dodging-proteus
- IUScholarWorks DOI: not yet deposited — Stage A
- Zenodo code DOI: deferred by decision — Stage B, before BRM submission
