# Verification and limitations | 核验日志

## Review scope of v2.2

This initial public release retains the supplied 98-reference curated archive. It is not a complete literature search or an independently replicated evidence review. Existing verification labels are inherited from the source compilation; they must not be interpreted as a claim that every article has been accessed or every effect reproduced. Only the targeted checks below were performed in the release preparation. Full-text checks, robust identification assessment, link audits and language review remain open.

## Targeted corrections

| ID | Change / outcome | Source | Review extent |
|---|---|---|---|
| R90 | 14% → about 15% average productivity in the final QJE version (issues resolved per hour); normalize published citation and add DOI. | [QJE 140(2), 889–942](https://doi.org/10.1093/qje/qjae044) | Abstract/conclusion and journal metadata; not replication |
| R12 | Complete 2026 volume citation at 1200–1240; use 2026 as BibTeX publication year while retaining 2025 online date in CSV. | [Review of Economic Studies 93(2)](https://doi.org/10.1093/restud/rdaf040) | Abstract and journal metadata |
| R96 | NBER record aligns with author list, publication citation, and pattern of changing returns to elite degrees. Normalize final article entry type. | [NBER 25955](https://www.nber.org/papers/w25955) | Prior release-preparation check of source abstract and publication record |
| R97 | NBER record aligns with core cutoff-score, first-job wage, and peer/network findings; not a direct causal estimate of internship returns. | [NBER 28450](https://www.nber.org/papers/w28450) | Prior release-preparation check of source abstract |
| R07 | Source supports 14% higher interview rate in the résumé audit; distinguish this from employment rate or percentage points. | [Labour Economics](https://doi.org/10.1016/j.labeco.2015.11.002) | Article abstract and study description |
| R04 | Reclassified as narrative review, not meta-analysis/systematic review, based on supplied research-method description. | [DOI](https://doi.org/10.1111/1468-0297.00405) | Editorial classification; independent full-text check pending |
| R98 | Reclassified as descriptive statistics/institutional report, not meta-analysis/systematic review, based on supplied method description. | Source in CSV | Editorial classification only; exact report version/link/content requires independent review |
| R02 | Correct BibTeX entry type to book. | [NBER book record](https://www.nber.org/books-and-chapters/human-capital-theoretical-and-empirical-analysis-special-reference-education-first-edition) | Metadata normalization |

The initial BibTeX has machine-readable volume, issue and pages split only where the source citation string is unambiguous. Incomplete author lists are preserved as “and others” rather than fabricated. Some ambiguous journal/working-paper combinations and secondary landing-page URLs are retained for later review.

The question dictionary for P01–P20 is an editorial reconstruction from the original labels and associations; P21 is retained. The conceptual framework now explicitly distinguishes liquidity from opportunity cost, productive information from positional costs, and efficiency from normative fairness. Those are conceptual clarifications, not new empirical findings.

## Review priorities

1. Check all DOI/source links, primary versus secondary links, and publication dates; replace secondary landing pages only with verified primary sources. R56 and R92 deserve particular attention; verify the latter's exact current working-paper version.
2. Complete all author names and publication metadata (including R07 shorthand), identify duplicated underlying datasets and paper versions.
3. Read all direct P01/P03/P05/P10/P21 sources in full, capturing outcome units, samples, comparison groups, assumptions, precision and table/page locations.
4. Reappraise the design classifications (including the 28 randomized/quasi-experimental tags) and stance labels with independent review. Do not use counts to summarize net effect.
5. Record date and method of each literature search and candidate inclusion/exclusion; add China/East Asia, vocational education and gender/family-cycle evidence.
6. Seek evidence of contrary mechanisms and null results; no claims of exhaustive review or causal consensus.

Use [CONTRIBUTING.md](CONTRIBUTING.md) for correction submissions. Do not silently overwrite disputed findings.
