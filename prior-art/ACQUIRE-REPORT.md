# Prior-Art Acquisition — Final Report

Mission: PRIOR-ART-ACQUIRE + PRIOR-ART-ACQUIRE-2 (completion lane)
Date: 2026-11-29
Library: `~/workspace/polymath-factory/prior-art/` — manifest: `MANIFEST.tsv` (24 rows)

## Coverage

- **Top-level items: 11 of 14 fully acquired** (items 2, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14).
- **Manifest rows: 20 of 24 ACQUIRED**; 3 PAYWALLED (2b, 3, 4); 1 FAILED (1).
- **Total acquired artifact bytes: 33,376,301** (≈33.4 MB: 17 PDFs, 2 HTML pages, 2 repo tarballs), each with a `pdftotext -layout` (or HTML-to-text) extraction beside it — 21 `.txt` extractions in total.
- Every present file was verified: PDF magic + `pdfinfo` page count + sha256 + byte size, and content-checked against its claimed identity (title page text). Two lane-1 files failed content verification and were replaced (see Corrections).

## Failed / paywalled — with evidence

| Item | Status | Evidence |
|---|---|---|
| 1 — Doyle 1979, *A Truth Maintenance System* (MIT AI Memo 521; AIJ 12:231–272) | **FAILED** | MIT DSpace bitstream for handle 1721.1/5733 returned **HTTP 429 on four separate attempts** on 2026-11-29 (server rate-limiting; the record and abstract are public, the bitstream was not retrievable). Journal version is Elsevier subscription. The only other open copy found — CMU IIIF's scan of the 1978 predecessor report (*Truth Maintenance Systems for Problem Solving*, thesis/TR-119) — serves **only its title page** through the file endpoint; the 1-page partial was fetched, identified, and deleted. Archive.org has no copy (title+creator search: 0 results). Retry of DSpace from an unthrottled network is the one remaining route. |
| 2b — de Kleer 1986, *Extending the ATMS* (AIJ 28:163–196) | **PAYWALLED** | Absent from the author's own complete Publications listing at dekleer.org (222 entries including the `Archive/` subdirectory, enumerated 2026-11-29) — the other two papers from the same AIJ issue (items 2, 2c) are there and were acquired. The journal is Elsevier subscription. |
| 3 — Belnap 1977, *A Useful Four-Valued Logic* | **PAYWALLED** | Springer chapter page (doi 10.1007/978-94-010-1161-7_2) offers subscription preview only; Semantic Scholar API reports `openAccessPdf: CLOSED` (queried 2026-11-29); the PhilPapers archive copy returned HTTP 403; the author's Pitt page links no PDF. The companion paper *How a Computer Should Think* is in the same position (Oriel Press 1977; Springer reprint 2019). |
| 4 — Giunchiglia & Serafini, *Multilanguage Hierarchical Logics* (AIJ 65(1):29–70) | **PAYWALLED** | Semantic Scholar API reports `openAccessPdf: CLOSED`; the Crossref record (doi 10.1016/0004-3702(94)90037-X) lists only Elsevier API content links; no author copy located on unitn.it / fbk.eu sites. Also issued as IRST TR 9110-07; no open copy of the TR located either. |

## Corrections discovered (citation + acquisition)

1. **MCS origin year: 1994, not 1995.** Giunchiglia & Serafini, *Artificial Intelligence* 65(1):29–70, January 1994 (Crossref + Semantic Scholar agree). The paste's "Multi-Context Systems 1995" is narrowed to 1994.
2. **UCAM-CL-TR-614 is January 2005, not 2001** — confirmed from the report's own face ("January 2005", "© 2005 Robin Milner", title *Pure Bigraphs*, 66 pp). Milner's bigraph programme dates to ~2001, but this technical report is 2005.
3. **Hansen & Ghrist: arXiv 2020, journal 2021.** arXiv:2005.12798 (May 2020); *SIAM Journal on Applied Mathematics* 81(5), 2021. The paste's "2021" is the journal year.
4. **Lane 1 had fetched the WRONG arXiv paper for item 9** — the file on disk was arXiv:2105.10189 (*Combining Transformer Generators with Convolutional Discriminators*, a GAN paper). Deleted and replaced with arXiv:2005.12798 (23 pp, title verified).
5. **Lane 1 had fetched the WRONG CIDR paper for item 8** — `CIDR13_Paper95.pdf` is Jindal et al., *How Achaeans Would Construct Columns in Troy* (column stores), not McSherry et al. Deleted and replaced with the actual *Differential Dataflow* (CIDR 2013, 12 pp, title/authors verified).
6. **Lane 1's CMU Doyle file was a 1-page title-page fragment**, not the report — deleted; item 1 recorded FAILED with the evidence above rather than as a silent partial.
7. **Semantic Units DOI** is 10.1186/s13326-024-00310-5 (J Biomed Semantics 15:7); the journal also published a correction (15:10) because the original publication swapped the authors' first/last names.
8. **VerSum authors** (already noted in row 13): van den Hooff, Kaashoek, Zeldovich — no "Beyer".
9. **Donto URL**: the paste's `donto.org/reports/donto-paper-2026-05-28` was wrong; the paper lives at `donto.org/pdfs/donto-paper-2026-06-03.pdf` (VERIFY lane's correction, confirmed by fetch: 17 pp, Thomas Davis, in-paper measurements dated 2026-06-03). Its performance/deployment claims remain author-reported.
10. **Managed MCS set completed**: the paste's three-paper set is now whole — IJCAI-11 paper 138 is *Managed Multi-Context Systems* (Brewka, Eiter, Fink, Weinzierl); the CEUR Vol-738 paper is Eiter, Fink, Ianni & Schüller, *Towards a Policy Language for Managing Inconsistency in Multi-Context Systems*; the JAIR paper (60:347–424, doi 10.1613/jair.5416) is Eiter & Weinzierl 2017.
11. **Radul & Sussman**: MIT-CSAIL-TR-2009-002 — document dated 13 Dec 2008, TR issued 26 Jan 2009, 52 pp (an early `file(1)` page-count reading of 6 was wrong; `pdfinfo` confirms 52).

## Notes

- All fetches used lawful open copies only: author homepages (dekleer.org, MIT course site), publisher OA PDFs (JAIR, BMC), arXiv, IJCAI/CEUR proceedings, project sites (donto.org, inkandswitch.com, terminusdb.com), and GitHub mirrors of author papers. Paywalled items were recorded, never circumvented.
- TerminusDB (12c) has no single canonical academic paper; the acquired artifact is the official explanation documentation (HTML + text extraction).
- The two tarballs (8a differential-dataflow repo, 14d CCF repo) passed `gzip -t` integrity checks.
