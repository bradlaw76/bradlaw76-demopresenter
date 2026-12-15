# Add a demo to the Demo Presenters library

This is the standard process for a **new source repository**. Start with [AGENTS.md](../AGENTS.md), [the source-readiness and grading standard](ARTIFACT_QUALITY_STANDARD.md), and [source review instructions](SOURCE_REVIEW.md).

## 1. Review the originating repository — read-only

- Use an authorized GitHub connection to read the source repo's current `README`, source runbook, demo storyline, and latest implementation/acceptance evidence.
- Or use the local `scripts/review-source.cjs` with a locally supplied **read-only** GitHub token. The public Pages site has no ambient private-repository authentication; source review must remain outside the public presenter.
- Confirm all **eight source-readiness inputs** from the [standard](ARTIFACT_QUALITY_STANDARD.md): origin, scenario, ordered walkthrough, owners/timebox, scripts/transitions, actual/conditional status, privacy review, and owner permission to publish.
- If a gate is missing, record `SOURCE_NOT_READY`; do not create a guessed presentation.
- Private links, tokens and operational logs remain **in the source repo/private handoff**, never in the public library.

## 2. Allocate ONE demo ID and timeboxed child IDs

- The parent ID identifies the entire demo. SSA is **P010**. The next distinct demo is **P011** if still available.
- A presenter, alternate timebox and numbered notes get child IDs such as `P011-1`, `P011-2` and `P011-3`. Revisions of the same artifact keep their ID.
- Read [the registry](P_REGISTRY.md) and [machine-readable registry](../artifact-registry.json); obtain the owner's P parent allocation and avoid duplicates.
- Create the collection at `demos/p011-<slug>/` (subject to actual assigned ID). The folder `index.html` is a landing page, not an alternative timebox.

## 3. Generate the standard files

Every demo collection must contain:

```text
demos/pNNN-<slug>/
  index.html                            # PNNN collection landing
  pNNN-1-presenter-<minutes>min.html   # Numeric child ID for current presenter
  pNNN-2-presenter-<minutes>min.html   # Optional alternate timebox
  pNNN-3-presenter-<minutes>min.md     # A distinct child ID for a notes artifact
  pNNN-b-runbook.md                    # PNNN-B mandatory full runbook
  pNNN-q-quality.md                    # PNNN-Q mandatory qualitative assessment
  pNNN-g-grade.md                      # PNNN-G mandatory letter grade
  pNNN-s-score.json                    # PNNN-S mandatory numeric score
  pNNN-i-improvements.md               # PNNN-I mandatory action plan
  pNNN-r-readme.md                     # PNNN-R mandatory per-demo README
  pNNN-m-manifest.json                 # PNNN-M mandatory artifact/variant manifest
```

Numeric children are examples; allocate only actual needed files. The fixed **B/Q/G/S/I/R/M** suffixes are used for every collection and do not consume numeric child IDs. Use [SSA P010](../demos/p010-ssa-direct-deposit/) as the reference.

## 4. Runbook and HTML requirements

- **B runbook:** audience, business problem, fictional/sanitized personas, source-readiness boundary, exact current story, one timed section per stage, each section's goal, audience highlight, click path, spoken words, next-speaker transition, fallback, and real/preview status. All chapter times must sum to the declared main duration.
- **Every HTML:** self-contained HTML5, mobile-friendly, keyboard-usable, actual section duration, speaker words, visible highlights, next/previous navigation, fallbacks, and direct visible links to **B** runbook and its own numbered notes. Link to the collection's **Q quality**, **G grade**, **S score** and **I plan**.
- **Mandatory phase closing:** Every major phase in every future demo talk track and timeboxed variant must end with a visible **Close & Transition · say this** block containing exactly two speakable sentences: (1) summarize the demonstrated capability and its business value, with truthful evidence boundaries; (2) connect it naturally to the next phase. The final phase bridges into Q&A or executive discussion. Mirror the wording in the runbook and numbered notes, include it within existing phase time, and make it editable, saved, exported and synchronized wherever those capabilities are enabled. No silent retrofit of historical editions.
- Alternative timeboxed versions must be coherent; historical scripts should be labeled and should never silently overwrite the current story.
- No live system integrations, writes, credentials, customer records or private source links in the public content.

### 4a. Optional version-controlled presenter text profiles

Use [P010-11](../demos/p010-ssa-direct-deposit/p010-11-presenter-40min.html) as the implementation reference for an owner-approved reusable editing workflow. The public presenter remains a complete, usable baseline without Git authentication. Apply the optional pattern to new presenters when requested; do not retrofit historical variants or infer authorization to publish customized wording.

1. **Local rehearsal:** place inline Edit beside each editable phase/subsection title without adding a toolbar row. Save plain text locally; Cancel discards uncommitted edits. Done collapses a phase or subsection; Reopen restores it, with local completion persistence. Keep timer, progress, copy controls, existing timings and canonical source behavior intact.
2. **Portable backup:** provide standalone HTML export and a validated, text-only JSON profile export/import. Reset text separately from the timer and completion flags. Never serialize a Git token, private repository name, or private metadata into public HTML.
3. **Private version history:** with explicit owner authorization, initialize a version-specific profile branch in the **existing originating private repository**, not a new repository by default. Use a convention such as `presenter/pNNN-child-profile` and `docs/presenter/pNNN-child-profile.json` (P010-11 uses `presenter/p010-11-profile` and `docs/presenter/p010-11-profile.json`). Keep the originating main/application branch untouched; no automatic merge or mirroring.
4. **Cross-device workflow:** finish local edits; open Git Sync; explicitly connect to the owner-selected private repository; Save to Git; then Load from Git on the other machine. The tokenless workflow uses the same JSON file with GitHub Desktop, VS Code, or an authorized Git client. Version history allows restoring an earlier profile **locally**, then committing a new revision if desired.
5. **Authentication and conflict safety:** prefer the tokenless workflow when a repository contains unrelated application source. Optional direct GitHub sync requires a short-lived fine-grained token, restricted to the owner-selected repository with Contents read/write. GitHub repository permissions are not branch- or path-scoped; app-enforced path restrictions are not equivalent to token permissions. Keep tokens in session memory only; never embed, persist, export or ask for them in chat. Verify private visibility before access and writes; use only the designated profile branch and file; check the latest blob SHA; stop on conflicts or incompatible baseline/schema; confirm writes and read back the saved profile. No automatic credentialed source browsing, background sync, or publishing edits.
6. **Acceptance:** verify exactly one two-sentence Close & Transition block for every major phase, including final Q&A or executive bridge; ensure both sentences are included in editable text, profile persistence and export. Also verify original narrative and schedule, unique IDs, keyboard controls, local save/cancel/reload, collapse/reopen, export/import/restore, refusal of public repositories and conflicting revisions, and no credential leakage. Separate mocked Git API tests and UI tests from real authenticated two-device sync. Keep remote sync conditional until owner-authenticated save/load and history restoration are independently verified.

Reference status: P010-11's editor and Git Sync dialog are live; static and mocked Git operations passed. Actual authenticated cross-machine synchronization remains **not verified**. See [implementation PR #3](https://github.com/bradlaw76/bradlaw76-demopresenter/pull/3) and the [current speaker notes](../demos/p010-ssa-direct-deposit/p010-12-presenter-40min.md).

## 5. Score and propose improvements

Use the [100-point seven-category A+ through F rubric](ARTIFACT_QUALITY_STANDARD.md#5-the-per-demo-score-grade-and-improvements). A new collection needs source READY and at least **80% / B−** before public publication.

- **Q:** category earned/max, evidence and deductions, review limitations.
- **G:** letter grade and exact band.
- **S:** category scores, total earned/max and percentage as machine-readable JSON.
- **I:** **exactly two short bullets under each of seven categories**: **Why** points were earned/lost; **Improve** one concrete action. Also separate any proposed improvements to the original demo implementation from updates to the HTML/runbook. No essay or unverified fix claims.
- Ensure Q, G, S, I and M link to the same reviewed version. Any rescore must be evidence-based, not automatic inflation.

## 6. Get approval for the PUBLIC release

Show the owner what will be public, the redactions, IDs, timebox URLs, source-readiness and score. Require explicit permission **for that exact public delta**, even when the underlying source work was previously authorized. Never automatically mirror private repos or deploy original project resources.

After approval, commit sanctioned content, read it back, validate relative links, update the global catalog and both registries. GitHub Pages activation/live-site behavior must be checked separately.

## 7. Link from the originating private repository

With permission, link **out** from the private repo's README/runbook to the public library. Do not publish a link back to a private source repo. Example:

- [Demo catalog](https://bradlaw76.github.io/bradlaw76-demopresenter/)
- [SSA collection P010](https://bradlaw76.github.io/bradlaw76-demopresenter/demos/p010-ssa-direct-deposit/)
- [SSA presenter P010-1](https://bradlaw76.github.io/bradlaw76-demopresenter/demos/p010-ssa-direct-deposit/p010-1-presenter-40min.html)
- [SSA runbook P010-B](https://bradlaw76.github.io/bradlaw76-demopresenter/demos/p010-ssa-direct-deposit/p010-b-runbook.md)
- [SSA improvement plan P010-I](https://bradlaw76.github.io/bradlaw76-demopresenter/demos/p010-ssa-direct-deposit/p010-i-improvements.md)

## 8. Activate Pages

On [GitHub Pages settings](https://github.com/bradlaw76/bradlaw76-demopresenter/settings/pages), select `Deploy from a branch` → `main` → `/(root)`, then Save. Verify an actual deployment before stating the site is live.
