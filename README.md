# Sukapha Studies — cumulative question integrity and formatting release

## Deployment
Extract this complete ZIP to the root of your existing GitHub Pages repository. Replace the previous index.html and ensure logo.webp, README.md and .nojekyll are also present. In Settings → Pages, use your existing publishing branch, root directory. Use the same site origin so existing browser-local progress remains accessible. Export a Backup before replacing the site. There is no new backend or data download; the existing CDN dependencies (Tailwind, Chart.js and fonts) still require internet. Original reference PDFs are not redistributed.

## Audit results

| Metric | Submitted build | New release |
|---|---:|---:|
| Prelims records | 9,327 | 9,327 |
| Assam History practice questions | 210 | 210 |
| UPSC Mains PYQs | 1,057 | 1,057 |
| APSC Mains topic-question entries | 400 | 400 |
| Total audited records / topic-question entries | 10,994 | 10,994 |
| Distinct Prelims IDs | 9,327 | 9,327 |
| Eligible for new scored mocks (old generator vs new integrity gate) | 8,276 | 8,254 |
| Answer unavailable (X), Prelims | 808 | 805 |
| Missing / blank A–D option fields | 2 | 0 |
| Explicit defective flags in supplied data | 7 | 2 retained drop flags |
| Newly audited structural-source-review quarantine | Not measured | 56 |
| Prelims source-reconstructed records | 0 in this release | 12 |
| Prelims with actual content or grouping-field edits | 0 in this release | 39 |
| Prelims stem/options edits (including entity/duplicate cleanup) | 0 in this release | 16 |
| Answer-letter changes | 0 in this release | 3 |

The before and after eligibility measures differ intentionally: the old generator did not guard against all malformed records. Practical *scored eligibility* is not synonymous with academic correctness. 1,073 Prelims records are not eligible for new scored quizzes or mocks, including unverified answers, unavailable answers, dropped items and unresolved structural problems. Masks overlap. 42 more distinct Prelims records have soft review candidates/fallbacks (not necessarily erroneous); 7 Assam History records have existing editorial notes/flags or a structural candidate. All are preserved. The previously identified Phulaguri Dhawa editorial wording/key warning is preserved, not adjudicated in this release.

## Implemented changes

- A shared, escaped, record-aware formatter recognises numbered, Roman and alphabetic statements, explicit Statement I/II, assertion/reason and matching lists, with readable source-preserving fallback. Long options stack; responsive matching lists have distinct headings and labels. Complex OCR and absent figures remain source-review matters rather than invented content. The same formatter is called by the principal QB, quiz, test and review, global PYQ, Assam History and Mains full-question views; condensed related-question previews intentionally remain text.
- Recovered CCE 2025 Q5 from corroborating published reproductions and checked its relationship to neighbouring questions. The official scan could not be independently accessed. Replaced duplicated Q1 contamination and fixed its recall link.
- Reconstructed CCE 2024 Q5; compared Q6 against the available scan without changing its text. Recovered additional CCE and CAPF questions and both UPSC missing choice sets. Twelve source-reconstructed records are documented in the CSV; the release records 7 as recovered from scans or directly recoverable source text and 5 from secondary reproductions.
- CCE 2018 Q34 now renders as matching lists. CDS 2026-II Q54/Q55 render as separate statements. Decoded 24 CDS 2024-II topic labels.
- Preserved question IDs, original exam labels, recall modules, historical attempt data, localStorage keys, backup/restore, subject filtering, timers, analytics, branding and collapsed microtopics. Reconstructed questions with changed concepts have updated recall mapping; one CAPF record moves from Economics to Environment. Economics now counts 868 questions; Environment 689; Polity 1,263.
- New mock and daily quiz pools use the common eligibility gate. Quarantined records have a source-review notice and retained original text; new scored generation cannot use them. No legitimate PYQ was deleted. Historical attempt records are preserved, not recalculated; historical reviews may display updated transcription rather than a frozen old stem. Keep a backup of the prior site and study data.

## Regression and limitations

- Automated structure/type scan and actual shared-parser execution for all 10,994 records. Token-multiset retention check across the formatter returned zero records with missing word/number tokens. This is not proof of perfect segmentation, punctuation fidelity, or source validity.
- Regression tests passed for CCE matching, CDS numbered statements, recovered UPSC matching choice sets, HTML entities, plain decimal/year/Article text, unsafe markup escaping, and quarantine eligibility. Node VM tests exercised actual application filtering, Economy/Polity/Environment navigation, recall modal dispatch and deduplicated post-quiz/mock recall queues with a simulated DOM.
- All inline JavaScript parses using Node.js; all Prelims IDs unique and unmodified. Assam History, Mains, Polity/Economics recall-bank and taxonomy data compared equal to their supplied versions.
- Full desktop/mobile visual and end-to-end browser tests were not possible because the local Chromium executable is missing. The responsive CSS and formatting are implemented but have not been visually verified in a real browser. Print and complex passages, nested structures, formulas and diagrams should be visually checked against exam papers. A handful of matching formats could only be displayed as fallback text.
- This is an automated bank-wide audit plus targeted source reconstruction, NOT a statement-by-statement academic verification of every question/answer against original papers. Prior source/answer statuses are retained unless evidence justifies adjustment. The exact changes, source URLs, remaining concerns and scored eligibility appear in the separately supplied Question_Bank_Quality_Audit.csv. Do not claim the product is academically error-free.

