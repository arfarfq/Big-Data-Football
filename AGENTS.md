# Project Guide

## Scope

- Follow `BDMM_HW_tasks copy.pdf`, especially pages 1-2 and 4.
- This project uses Neo4j to analyze football transfers in `project.ipynb`.
- Keep headings concise and add one brief description under each heading.
- Keep changes focused on the user's request; preserve unrelated code and outputs.

## Assignment Requirements

- Groups have at most two students. Database preparation is shared (30%); each student answers one task individually (70%).
- Task 1.A: identify career pathways that help aspiring professional players make better decisions.
- Task 1.B: identify promising football investments and assess returns and financial risk.
- The individual task has not yet been confirmed. Do not silently choose one.
- Define assumptions, data selection, query sequences, and quantifiable measures alongside the notebook code.
- Justify database transformations and demonstrate measurable benefits to queries.
- Evaluate query performance and explain algorithm choices and tuning where used.
- Interpret results, test alternative assumptions, and discuss reliability and limitations.
- External data is optional; cite its source and explain the relevance of added features.

## Current Work

- The notebook contains graph inspection, duplicate-name checks, season parsing, fee classification, transfer ages, season nodes, club/country summaries, and indexes.
- Added model elements include `Season`, `IN_SEASON`, `TRANSFERRED_TO`, and `TRANSFERRED_TO_COUNTRY`.
- Transfer properties include `seasonYear`, `feeRaw`, `feeCategory`, `feeAmount`, and `ageAtTransfer`.
- These are preparation and exploratory summaries; a complete individual task answer and performance comparison are still needed.
- Saved notebook outputs are historical evidence, not proof of the current database state.

## Data and Query Rules

- Preserve raw values and document conversion rules, exclusions, and missing-data treatment.
- Do not merge players solely because their names match; use stable identifiers.
- Check transfer relationship multiplicity before aggregation. Saved counts for `FROM_CLUB` and `TO_CLUB` exceed the transfer count, so investigate duplicate or multiple club links.
- Verify fee currencies before combining amounts. Removing currency symbols does not convert currencies.
- Keep unknown fees distinct from zero-fee transfers. Report known-fee coverage and sample sizes with financial results.
- Check season ordering and use timestamps where suitable for chronological career or resale analysis; avoid inventing order within a season.
- Document whether country summaries include domestic transfers and self-links.
- Country membership is not a league identifier. Add sourced league data if the chosen analysis needs it.
- Interpret `PLAYS_FOR` using the actual schema: the supplied diagram connects players to countries, not clubs.
- Correct the trade-balance query before interpreting it: aggregate incoming and outgoing edges separately. `sum(DISTINCT amount)` can discard different edges with equal amounts.
- Fee growth and transfer balances are proxies; actual investment returns require additional costs and revenues.
- Rebuild derived summaries after relevant source data changes and verify their counts and totals.

## Notebook Workflow

- Separate preparation, analysis, performance evaluation, and conclusions with clear headings.
- Prefer repeatable writes using `MERGE` and `IF NOT EXISTS` where appropriate.
- Keep credentials out of newly written code and documentation; use environment variables when revising connection setup.
- Use read-only checks for validation where possible. Do not execute the entire notebook casually: it contains database writes.
- After code changes, check notebook validity and use targeted data checks appropriate to the change.
- Before submission, run all code cells in order against the intended database and inspect errors and outputs.
- Support performance claims with comparable baseline and revised queries, matching results, execution plans, DB hits, and repeated timings under documented conditions.
- Do not invent results, measurements, or claims that saved output cannot establish.

## Next Steps

1. Confirm task 1.A or 1.B and define a focused question and measurable outcome.
2. Audit identifiers, club links, fee units, missing values, and chronological ordering; fix the balance aggregation.
3. Implement the individual analysis. For 1.A, consider age/position cohorts and subsequent transfer outcomes; for 1.B, consider acquisition/resale histories and risk, with clear proxy definitions.
4. Report ranked results with sample sizes and test sensitivity to time windows, missing fees, and minimum evidence thresholds.
5. Compare query performance before and after the relevant design/index changes.
6. Export a final schema diagram and write the report using the supplied template.
7. Execute and review the final notebook, then prepare both submission channels.

## Deliverables

- Moodle: an executed Jupyter notebook with brief assumptions and query-purpose annotations, plus the Word report.
- Word report: plain formatting, font size 12, at most three text pages plus one visualization page (four pages total). Do not submit a PDF report.
- Follow the supplied template: assumptions; database transformations and redesign; final schema visualization; chosen task and decisions; results with an optional visualization; interpretation.
- Database transformations and the final schema are shared between group members; task answers are individual.
- Google Form: copy the Word text by section and upload the schema visualization plus any optional results image.
- Word filename: `<group number>_<surname>.doc`, as specified in the brief.
- The brief also gives `.doc` for the Jupyter notebook, which conflicts with the required notebook format. Keep the notebook as `.ipynb` and verify the intended filename with the instructor or Moodle instructions.
