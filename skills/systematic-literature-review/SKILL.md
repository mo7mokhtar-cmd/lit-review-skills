---
name: "systematic-literature-review"
description: "Plan, run, audit or revise a systematic or scoping literature review (PRISMA, registration, screening, extraction, κ, recall tests, deposits, editor responses). Use for any lit review work."
---

# Systematic literature review

A workflow for reviews that must survive an editor who checks every number against the files. It was distilled from a PRISMA 2020 review that went through registration, dual screening, double extraction, an editorial audit, a known-item recall test and an open OSF deposit. Most of what is below exists because an editor or co-author found a gap that the earlier version did not guard against.

The one idea behind all of it: **every claim in the paper must trace to a file, a script and a dated decision.** Reviews fail revision on provenance and inconsistent denominators far more often than on synthesis.

## 0. Working rules (apply in every stage)

- **Raw data are read-only.** Keep a `DATA/` folder that no step edits in place. Every derived file is written by a script in `code/` into a new, dated folder (`<task>_YYYY-MM-DD/`). Earlier versions stay untouched; never overwrite a submission folder.
- **Continuity file.** If the assistant has no memory between chats, keep a `BRIEF.md` per paper: why, what is settled, data locations with checksums (md5) of the master workbooks, the step plan, open decisions with a recommendation each, and a dated log updated at the end of every session. Read it first.
- **One script, one set of counts.** Regenerate every count (records, reports, studies, rows, denominators) from stable record IDs in one script that exits non-zero if any target fails to reconcile. Every number in the abstract, text, figures, tables, cover letter and deposit comes from that output. Three different word counts or two ARIs for the same subset is what editors catch.
- **Records ≠ reports ≠ studies.** Keep them as separate counts everywhere (PRISMA requires it). Track multi-report studies and multi-city studies explicitly.
- **Decisions belong to the author.** Choices that change the paper's claims, scope, journal, authorship, release unit or what is disclosed are put to the author with a recommendation and recorded as dated decisions (D1, D2, …). Do the reversible groundwork meanwhile.
- **Report faithfully.** If something cannot be verified (a model version, a file's history, whether a host deletes old versions), say so in the text rather than guessing.

## 1. Protocol and registration

- Follow PRISMA 2020 (Page et al., 2021) and PRISMA-S for the search; use PRISMA-ScR for scoping reviews. Plan to submit both checklists with page numbers of the *current* version.
- Register before screening. PROSPERO only takes health outcomes; otherwise use OSF with the Generalized Systematic Review Registration Form (GSRRF). State honestly which parts were prospective and which retrospective (e.g. search strings fixed before any screening decision).
- **Deviation log.** Number every post-registration change (R1, R2, …) in a supplementary table: date, stage, type (amendment / specification / correction / disclosure), registered field, what changed, reason, effect on results, date posted. Post each to the registration as it happens. Cite the R-number in the methods where it bears on results. Keep the count of deviations in the text in sync with the table.
- Fix dates once: the eligibility window, the search date, and the tier/assessment date. A conflicting end date across text, table and registration is a classic editorial finding.

## 2. Search

- Two or more databases (e.g. Scopus and Web of Science Core Collection) with strings recorded verbatim; no hidden limits: apply document type, language and year as recorded exclusions so counts are raw.
- Add other methods and keep them in the flow: backward chaining from a key review, forward chaining from seminal papers, discovery searches (e.g. Crossref API). Record every route.
- **Search ledger** (supplement table): for every route, interface, exact string and limits, date run, export filename, raw hits, deduplicated hits, records screened.
- Deduplicate by normalised DOI, then fuzzy title match with a threshold fixed in advance (e.g. token-sort ratio ≥ 92 within one year). Log every removal.
- Hand-assembled metadata (chaining, discovery) should be re-fetched by DOI before screening; if it is corrected later, re-screen the affected records and report κ as first screened, with re-screens as corrections.
- **Known-item recall test** (do it before an editor asks): take the reference lists of included reviews as a known-item set, match by DOI or normalised title against everything retrieved (including raw exports before dedup), have both screeners judge unmatched candidates independently, reconcile, and report recall = found ÷ (found + eligible misses), overall and for the databases alone. Exclude the chaining source from testing its own route. Then decide (author's call): extend the search (amend the registration first) or narrow the claims to "the retrieved literature" and put the gaps in Limitations. Missed eligible items can be extracted as a flagged sensitivity set kept outside the registered corpus.

## 3. Screening

- Two screeners, independent, blind to each other, at title/abstract and full text. Pilot each stage against a pre-specified κ (e.g. 0.70). If a pilot fails, revise the criteria as registered and re-pilot on fresh records; return the failed pilot's records to the pool.
- Write numbered exclusion codes (E1…En) and record when each was added. Keep a dated **rulings register** for hard cases and write it mechanically into both screeners' workbooks.
- Rules worth stating: when a record without an abstract advances; that no liberal rule applies at full text; that a later ruling can reverse agreed exclusions only towards inclusion, never an agreed inclusion.
- Screen in randomised batches; monitor κ per batch for drift. Report κ with 95% CI per stage.
- **AI assistance in screening or extraction.** Disclose exactly which stage, which tool and version, who confirmed each decision, and what κ then measures (agreement between an assisted and an unassisted screener). Check the version against the release date and the contemporaneous files; if the record does not name it, say the version was not recorded. Keep the conversation or prompt as evidence. If decisions still depend on assistance, the cleanest fix is a blind hand re-screen of those records by two people, with κ reported. Use the same disclosure words in the methods, deviation log, title-page declaration, cover letter and registration, and declare writing assistance separately (publisher AI policy).

## 4. Data extraction and coding

- Build a codebook before extraction: every field, type, allowed values, definition, examples. Study-level fields (setting, income group with its vintage, method choices, sensitivity and uncertainty analyses, data availability) and item-level fields (name, dimension, definition, role, verbatim source with page, and any classification).
- Define derived fields exactly in the codebook (e.g. which roles "count", what makes a study "fully classified"). Ambiguous derived counts produce several competing numbers in the text.
- One coder extracts all; a second codes a random sample (e.g. 15% of rows) independently with the judgement fields blank. Report κ **as returned** and **after calibration**, with CIs. Every calibration gets an ID, a date, and is applied retroactively to all rows of its class; keep the first-coded snapshot so the coding history can be shown.
- Studies added after extraction closes: extract in full by both coders and report their κ separately, not pooled.
- For quality appraisal where risk-of-bias tools do not fit, appraise against the relevant methods literature with explicit, countable criteria; an analysis not reported counts as absent.

## 5. Synthesis and claims

- Match each claim to its denominator and state it with the count: "12–40 of 210 (5.7–19.0%)", not "few". Give bounds when some units are unclassifiable, and say which way they were bounded.
- Limit temporal claims ("first appeared") to "earliest documented appearance in the reviewed corpus" unless search recall supports more.
- Separate historical facts (what was available at publication) from the assessment date.
- Put sensitivity scenarios (quality-adjusted, subset, leave-one-out) beside the headline, not only in the supplement.
- Descriptive reviews state that no inferential test is applied.
- Keep results out of the methods section.

## 6. Writing and references

- **For any prose (sections, abstract, cover letter, response to the editor, registration updates), use the human-academic-prose skill.** The text should read as a careful human scholar wrote it, in the author's own voice.
- Use the journal's register and spelling; APA 7 author–date unless told otherwise; grouped citations in alphabetical order.
- Check every reference: DOI resolves, metadata (authors, year, volume, pages) match the source. Mark anything added beyond the verified list "check DOI before citing".
- Prose audit before submission: no placeholders or bracketed notes left in, every number matches the results files, no claim stronger than its evidence (replace unbacked comparisons with an evidence pointer), no hype or filler vocabulary. A style pass never changes a number, result or citation, and it is not a way around AI-use disclosure.
- Word counts: state what is counted (body only, or with abstract, captions and references) and use one figure everywhere.

## 7. Open deposit

- Deposit the screening workbook, deduplication log, extraction tables, codebook, calibration register, analysis outputs and all code, with a README, manifest, change log and a rebuild script that reproduces every output from the deposited files. Verify it reproduces byte for byte before posting.
- Licences: CC BY 4.0 for the corpus; ODbL for anything derived from OpenStreetMap. Attribute every source licence in the data availability statement.
- **Copyright:** do not deposit abstracts; shorten long verbatim quotations (e.g. keep the first sentence of anything over ~150 characters, with page and full length noted; full text on request). Keep the full versions in a private folder clearly marked not for upload.
- On OSF, uploading over a file keeps the old version downloadable. To remove content, delete the file and upload anew, and check the old link no longer serves it. Files attached to a registration are frozen.
- Log each deposit change as a deviation if it changes what the registration said would be shared.

## 8. Revision after an editorial or peer review

1. Read the editor's file in full and **verify each point against the files** before planning: confirmed, confirmed and fixable, or to verify.
2. Write a revision plan as work packages in the editor's priority order: what to do, which files change, effort, and a "done when" test (usually: a co-author can trace it to a file and every document says the same thing).
3. Record the author's decisions (D1…) with dates; ask a named independent checker to verify chronology, flow and counts.
4. Revise in a new versioned folder; regenerate all numbers from the one counts script; rebuild PRISMA flow, tables and figures from the same output.
5. Point-by-point response: quote each comment, say what changed and where (section, table, line), and give the number before and after when it changed.
6. Keep companion papers that cite the review (data paper, sensitivity paper) consistent with whatever version is accepted, and do not describe the review as "under review" before it is submitted.

## Final checks before any submission

- [ ] PRISMA flow, text, abstract and cover letter give the same records / reports / studies.
- [ ] Every κ, count and percentage matches the counts script output.
- [ ] Deviation table count matches the text; every deviation posted.
- [ ] AI-use disclosure identical in all documents.
- [ ] PRISMA 2020 (and PRISMA-S / ScR) checklists with current page numbers.
- [ ] References DOI-checked; no placeholders left.
- [ ] Deposit reproduces every output; no abstracts or long quotations; licences stated.