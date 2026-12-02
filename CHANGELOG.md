# Changelog

This collection is a living resource. Notable changes to its content and structure are listed here.
Each release on GitHub is archived on Zenodo with its own DOI; the concept DOI [10.5281/zenodo.23047297](https://doi.org/10.5281/zenodo.23047297) always resolves to the latest version.

## Unreleased

### Structure
- Website at https://mwolfien.github.io/ten_topics/ with one page per topic, full-text search, an "all references" page, schema.org metadata, a sitemap and `llms.txt`/`llms-full.txt` for LLMs. It is built by `scripts/tentopics.py site` and deployed automatically.
- Downloads of all references (and per topic) as BibTeX and CSL-JSON, plus the topic structure as JSON.
- Release helper `scripts/tentopics.py release-notes` and release checklist in `RELEASING.md`.
- Pilot of interactive, bilingual learning modules under `learn/` (German and English): lessons in Markdown with dropdown quizzes, matching exercises, reflection questions and "why this matters for you" notes for five audiences. First module: history and development of medical informatics. See `learn/README.md`.
- Second learning module: therapy, guidelines and patient-centred care, following a lung cancer case from screening to the tumour board and therapy over time. It builds on the first module.
- Learning path: modules have an order and can build on each other (`order`, `builds_on`); module pages show "builds on" and "continue with" links, `[[module-id]]` links between modules, and a new `case` block for running patient cases.
- Courses: learning modules are grouped by course (`learn/courses.yaml`) and show the lecture they are based on – "Einführung in die Medizininformatik" (history), "Grundlagen der Medizin" (therapy) and "Informationssysteme im Gesundheitswesen" (winter term 2026/27).
- Third learning module: HIS, LIS and RIS/PACS – how clinical information systems work together, following one patient's data through admission, laboratory, radiology and a transfer, with HL7 v2 messages to read and a failure scenario. Markdown code blocks are now supported in modules.
- First self-paced exercise, "Wenn Systeme sich nicht einig sind" / "When systems disagree" (90 minutes), for the HIS, LIS and RIS/PACS lecture: an unknown emergency patient is identified later and the PACS misses the merge. Exercises (`kind: exercise`) show solution notes only after an own answer, keep answers locally in the browser and let readers download them.
- Fourth learning module: specialised clinical systems from the workstation to the biobank (CPOE, tumour board, OR management, PDMS, biobank), following Mr Krause from the therapy module and analysing each system with a five-question grid. Topic pages now list the learning modules on that topic, and modules link to topics in the text (`[[topic:id]]`).
- Fifth learning module: communication standards I – HL7 v2, CDA, DICOM and IHE profiles, plus communication patterns, the communication server and xDT – following Mrs Müller's discharge across organisational and sector boundaries (lecture by Kathrin Sobe).
- Sixth learning module: clinical decision support & AI – rules, scores and pathways, integration (CDS Hooks, five rights), validation (PPV, threshold, calibration, external validation), real-world systems (Epic Sepsis Model, TREWS, shortcut learning) and regulation (MDR rule 11, AI Act), following Maria K.
- Second self-paced exercise, “Ein CDSS selbst bauen – und prüfen” / “Build and test a CDSS yourself”: a Python notebook with synthetic data from two hospitals that runs directly in the browser (JupyterLite, `lab/`) or locally after download, in German and English (one shared synthetic data set). Exercise questions can be published before their solution notes.
- Sample solution for the CDSS exercise, in German and English: the questions on the page show their solution notes after an own answer, and the solution notebook sits in a collapsed section at the end of the page (in the browser in its own folder, or as a ZIP), so it is not right next to the task.
- Quiz options and match items are shuffled when the site is built, so the order in which they were written no longer gives answers away (`shuffle: false` keeps a natural order).
- Bilingual website frame: navigation, footer, search and a German start page at `/de/`, with a language switch on every page and `hreflang` links between language versions. Topics and references stay in English.

### Content
- Added titles, journals and PubMed IDs to 94 references (from PubMed).
- Corrected the year of the cBioPortal paper (Gao et al. 2013, previously listed as 2016).
- Added three references for the first learning module (Haux 2006, Berg 2001, Sittig and Singh 2010) four for the second (Elwyn et al. 2012, Basch et al. 2016, de Koning et al. 2020, Gladstone et al. 2025) and two for the third (Winter et al. 2023, Carraro and Plebani 2007) four for the fourth (Bates et al. 1998, van der Sijs et al. 2006, Haynes et al. 2009, Sendelbach and Funk 2013) two for the fifth (Dolin et al. 2006, Benson and Grieve 2021) and nine for the sixth (Wong et al. 2021, Adams et al. 2022, Zech et al. 2018, Agniel et al. 2018, Finlayson et al. 2021, Singer et al. 2016, Evans et al. 2021, Collins et al. 2024, Vasey et al. 2022).

## 2026-09

### Content
- Added 40 references published 2024–2026, mostly from Q1 journals, across all ten topics and the additional topics, e.g., ethics and regulation of LLMs, the EU AI Act, ambient AI scribes, federated learning governance, the European Health Data Space, LLM-based information extraction, FHIR and LLMs, OHDSI/EHDEN, data quality for AI, LLMs in clinical decision-making, retrieval-augmented generation, dashboards, research infrastructures, and disease maps.
- Linked the published article ([Wolfien et al. 2023](https://doi.org/10.2196/45948)).
- Fixed malformed and unregistered DOIs, normalized links to `https://doi.org/`, removed an empty link and fixed typos.

### Structure
- Content moved to machine-readable files: `data/topics.yaml` and `data/references.yaml`. `README.md` is now generated by `scripts/tentopics.py`.
- Added automated checks: data validation, README consistency, and monthly DOI/link checks.
- Added a CC BY 4.0 license, `CITATION.cff`, contribution guidelines, and issue and pull request templates.

## 2023

- Initial collection accompanying the article "Ten Topics to Get Started in Medical Informatics Research" (J Med Internet Res 2023;25:e45948), including additional topics on computational infrastructure and disease maps, and a literature update for Q3 2023.
