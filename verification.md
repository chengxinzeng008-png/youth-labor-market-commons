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

1. Check all DOI/source links, primary versus secondary links, and publication dates; replace secondary landing pages only with verified primary sources. R56 deserves particular attention; R92's December working-paper version has been verified, but its quantitative claims need a separate full-text review before updating the June-version summary.
2. Complete all author names and publication metadata (including R07 shorthand), identify duplicated underlying datasets and paper versions.
3. Read all direct P01/P03/P05/P10/P21 sources in full, capturing outcome units, samples, comparison groups, assumptions, precision and table/page locations.
4. Reappraise the design classifications (including the 28 randomized/quasi-experimental tags) and stance labels with independent review. Do not use counts to summarize net effect.
5. Record date and method of each literature search and candidate inclusion/exclusion; add China/East Asia, vocational education and gender/family-cycle evidence.
6. Seek evidence of contrary mechanisms and null results; no claims of exhaustive review or causal consensus.

Use [CONTRIBUTING.md](CONTRIBUTING.md) for correction submissions. Do not silently overwrite disputed findings.

## V2.3 full-text discovery audit — 2026-12-18; R92 follow-up — 2026-12-26

Each of 98 IDs was queried by exact title plus PDF/working paper terms. Ambiguous results were queried again by authors, exact publisher, official repository or institution. For author-list pages the actual PDF links for R31/R32 were opened. Publisher and university records established key bibliographic corrections. The final CSV uses only observed URLs and distinguishes an indexed PDF/HTML body from a repository listing, public web article, partial coverage, conditional access, and no reliable public full-text location. It does not claim that all files were actually downloaded or opened anonymously, that public copies have an open reuse license, or that the studies' results/appendices have been verified.

The original audit found 91 public-text routes. The 26 December follow-up moves R92 from conditional access to the indexed PDF/file class after opening the author-linked PDF. The table reflects the updated inventory.

| Access class | Count |
|---|---:|
| Indexed PDF/file routes | 79 |
| Indexed full-text HTML | 2 |
| Institutional download listing | 5 |
| Institutional public webpage | 6 |
| Partial coverage | 3 |
| Conditional access unverified | 0 |
| No reliable public full text located | 3 |

### Specific version and source corrections

- R07: publisher/working paper records confirm all four authors.
- R26: use title-based NACE article URL.
- R56: original-edition JSTOR book record; the original SEP guide remains a secondary reading, not Rawls's book.
- R57: the publisher lists the Handbook chapter as 2015, vol. 2, pp. 217–300, DOI 10.1016/B978-0-444-59428-0.00005-9; cite that rather than the 2016 JEL article.
- R90: published QJE article is Open Access (CC BY-NC), reports 15%; NBER Nov 2023 revision at WP31161 reports 14%. Never merge the estimates.
- R91: match the original archive's August 2026 revision via Stanford DEL PDF; earlier versions have different estimates.
- R92: replace ResearchGate as main source with SSRN 5425555 June 2026 variant. SSRN main record was revised 2 Dec 2026. The SSRN download gate has not been independently tested. On 26 December 2026, the [author research page](https://sites.google.com/view/mahdi-hosseini/research) provided a [141-page working-paper PDF](https://raw.githack.com/s-mahdihosseini/Website/77faf821d74423caea130e0748769bda0e3087e9/GenAI_Senbias_12_1_2026.pdf) whose cover identifies the 1 December 2026 version and SSRN 5425555; the author page lists a revise-and-resubmit at Journal of Labor Economics. PDF access and version are verified, not open reuse rights or the identification strategy. The December draft's sample and estimates differ from the June draft; retain the June-version methodology and results in the CSV until a separate version-specific review.
- R95: publisher confirmed Journal of Political Economy, 133(12), 3762–3800 (Dec 2025), DOI 10.1086/737233; the article is CC BY-NC. Original arXiv entry now a supplemental source.
- R02: official first-edition chapter directory and examples located; chapter completeness not verified. R58/R59 contain grouped sources; only the specified component has a public text route. R51/R56 full books and R35 article are unresolved.

A future link-check release should independently test anonymous downloads and confirm exact versions/rights; it should not interpret an inaccessible site as proof that no public version exists. Formal-citation fields include verified publication/index records or inherited primary source URLs; they are not a certification of every DOI/metadata value.
