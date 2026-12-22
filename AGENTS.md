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

## Tutorial Methods

Treat the local tutorials as the class baseline. Project sources are `Tutorials/BDMM_Lab1.ipynb`, `Tutorials/BDMM_Lab2.ipynb`, and `Tutorials/BDMM_Lab3.ipynb`; their source cells match the corresponding notebooks in `../Tutorials/Lab_<n>/`. Additional course context comes from Labs 4-7 in that parent folder and Lab 1's supplementary `Cypher.md`, `cheat_sheet.md`, and `setup_reading_graph.cypher`.

| Lab | Methods covered |
| --- | --- |
| 1: Neo4j basics | Graph and instance modelling; nodes, labels, properties, relationship direction; Python driver and read/write transactions; schema exploration; `MATCH`, `WHERE`, `RETURN`, ordering and pagination; paths, counts and averages; `CREATE`, `SET`, deletion; fanout and supernodes. Supplementary files cover `MERGE`, parameters, `WITH`, `OPTIONAL MATCH`, and bounded variable-length paths. |
| 2: Cypher analysis | Aggregation and ranking; `DISTINCT`, `collect`, `UNWIND`; multi-pattern queries and Cartesian products; `OPTIONAL MATCH`; numeric and string filters; `WITH`; list predicates such as `all`/`any`. |
| 3: Graph data science | Schema/property/constraint inspection; in-memory graph projection, listing and dropping; project-run-write workflow; stream/stats/mutate/write modes; PageRank, Label Propagation, Node Similarity, and an introduction to Dijkstra. See details below. |
| 4: MongoDB basics | BSON documents and collections; PyMongo connections and inspection; find/projection/sort/limit; comparison, logical, nested-field and array queries; insert/update/replace/delete; upserts and update operators. |
| 5: MongoDB aggregation | Ordered pipelines using `$match`, `$group`, `$project`, `$sort`, `$limit`, `$out`; counts, averages, extrema, rounding, calculated fields, and early filtering. |
| 6: MongoDB modelling | `$unwind`, `$lookup`, `$set`/`$addFields`, `$merge`; embedded, referenced, and hybrid models; query-dependent modelling tradeoffs and equivalent analyses across models; index/explain examples. |
| 7: MongoDB performance | Single-field, compound and multikey indexes; index prefixes/order and equality-sort-range guidance; explain plans, index vs collection scans, execution statistics; unique/partial/sparse/TTL properties; hiding/removing indexes and write costs. Also modelling patterns, antipatterns, replication, sharding, CAP, and read/write concerns. |

### Lab 3 Baseline

- PageRank: unweighted, transfer-fee weighted, and reversed-direction weighted club graphs; `maxIterations` and `dampingFactor`; stored scores and ranking comparisons.
- Label Propagation: club communities based on shared players; weighted projections; composite player-count/fee weights and fee normalization; stored community IDs and derived community relationships.
- Node Similarity: club-to-player-country profiles; Jaccard examples with `topK`; stats, stream and write modes; persisted similarity relationships. Overlap is described as another metric, but the worked calls use Jaccard.
- Dijkstra: shortest-path concepts and positive weights are introduced; the notebook provides no worked implementation.
- Lab 7 discusses text indexes, but its example creates an ordinary field index. Distinguish described topics from implemented examples.

### Extend Beyond Class

- The user requires the project to expand beyond the tutorials. Label tutorial baselines, project adaptations, and original extensions explicitly in the notebook and report.
- Repeating football PageRank, reversing edges, adding fee weights, normalizing fees, running Label Propagation, or producing Jaccard rankings alone does not establish an extension: Lab 3 already covers these.
- Develop a task-specific extension, such as chronological career outcomes by age/position, acquisition-to-resale analysis, time-window comparisons, or recommendations evaluated against subsequent observed outcomes. These are options, not a confirmed task choice.
- Compare the extension against a simple baseline, define its measures, report sample sizes and missing-data coverage, and test sensitivity. For temporal evaluation, build scores from earlier data and evaluate on later observations.
- A new algorithm is optional. Justify any algorithm or tuning through the chosen question and evidence; adding complexity alone is insufficient.
- Measure both analytical value and query performance. Adapt MongoDB modelling/performance principles where relevant without adding a MongoDB implementation to this Neo4j project.
- Reconcile tutorial examples with this project's schema: Lab 3 uses `numericFee`; this notebook uses `feeAmount` and `feeCategory`. Verify projection direction, duplicate edges, and weight scales rather than copying examples unchanged.
- Keep `summary.md` very brief and aligned with the tutorial baseline and extension requirement.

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

## Confirmed Task and Added Analysis

- The user has chosen **1.A: career pathways**. This supersedes earlier notes that the task is unconfirmed; do not ask them to choose again.
- Preserve existing notebook content. The user authorized additions only and requested that improvements to the first portion be reported separately.
- The appended analysis studies young permanent arrivals, their next observed moves, and nominal GBP fee growth within a configurable season horizon.
- It adds endpoint/identifier checks, one observation per player, coverage reporting, club/country-route rankings, age/position cohorts, a later-period Brier evaluation, sensitivity checks, and direct-link performance comparisons.
- Growth is a market-demand proxy, not wages or overall career success. Unobserved or ambiguous outcomes must remain distinct from failure.
- Follow the user's original notebook style: simple sequential Cypher strings passed to the existing `execute_read` / `execute_write` helpers and `pprint`. Avoid new Python helpers, caches, loops, and analysis logic.
- Reuse prepared seasons, ages, fee fields, and country routes. The added sequence creates only analysis fields and `A1_ENTRY` / `A1_NEXT_TRANSFER` links; reset queries remove only these derived links. The original 75 cells remain unchanged.
- At implementation time, the Neo4j plugin had no registered database connection. Added cells must be executed against the user's database before claiming live query validation, results, or performance improvements.
