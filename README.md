# kldb-job-platform

This project continuously maps each job posting to a KldB code, so that it's easy to see which occupations are in demand in Germany, where, and how that changes over time.

Job postings are free text, and the same job often appears under many different titles. Mapping each posting to a standard occupation code (KldB in Germany, ESCO in the EU) makes postings comparable and countable.

## Status

Work in progress. Currently in Phase 0 (Discovery). Planned completion: May 2027.

## How it works (planned)

1. **Collect:** fetch new job postings every day from the Bundesagentur für Arbeit job search and store them as they arrived.
2. **Organize:** clean the postings, remove duplicates, keep their history when they change, and structure them into tables for analysis.
3. **Code:** assign each posting a KldB occupation code with an LLM that works its way down the KldB hierarchy.
4. **Watch:** monitor the pipeline and the classification quality, so problems are noticed early.

## Project tracking

Work is planned and tracked in this repository's [issues](../../issues) and [milestones](../../milestones).
