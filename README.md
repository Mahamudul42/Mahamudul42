<div align="center">

# Hi, I'm Mahamudul Hasan

**Software Engineer · Applied ML Researcher · PhD Candidate**  
Building reliable, human-centered systems at the intersection of **backend engineering, recommender systems, and LLMs**.

[![Website](https://img.shields.io/badge/Website-Portfolio-2563EB?style=flat-square&logo=googlechrome&logoColor=white)](https://mahamudul.pp.ua/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mahamudul-m/)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Publications-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=_Jit0HQAAAAJ)
[![Email](https://img.shields.io/badge/Email-Contact_me-555555?style=flat-square&logo=gmail&logoColor=white)](mailto:hasan181@umn.edu)

</div>

## About me

I'm a PhD candidate in **Computer Science & Engineering at the University of Minnesota Twin Cities**, working with **GroupLens Research**. My focus is on making personalization systems more useful, controllable, and trustworthy—and on the engineering needed to run them reliably for real users.

I enjoy the full cycle: **designing an approach → implementing it → validating behavior → evaluating impact**. I also build backend and full-stack products outside my research.

- **Engineering interests:** backend services, APIs, performance, reliability, and scalable ML systems
- **Research interests:** recommender systems, human-centered AI, LLM-based ranking, preference elicitation, and multimodal personalization
- **Current work:** [POPROX](https://poprox.ai/) — personalized news with real subscribers and field evaluations

## POPROX — engineering across a live personalization platform

At [GroupLens Research](https://grouplens.org/), I contribute to [POPROX](https://poprox.ai/), an NSF-funded, collaborative research platform that delivers personalized news to real subscribers. My work spans **backend/data infrastructure, web applications, recommendation pipelines, shared domain models, and research experiment workflows**.

I have authored **50+ pull requests** across the POPROX repositories. A few examples of my **merged** contributions:

| Repository / area | What I contributed | Examples |
| --- | --- | --- |
| [**poprox-storage**](https://github.com/CCRI-POPROX/poprox-storage) | Database/schema changes for personalized preview images; entity data support; experiment opt-out logic; article-package export to Parquet/S3. | [Image schema](https://github.com/CCRI-POPROX/poprox-storage/pull/73) · [Entity storage](https://github.com/CCRI-POPROX/poprox-storage/pull/151) · [Dataset export](https://github.com/CCRI-POPROX/poprox-storage/pull/167) · [Opt-outs](https://github.com/CCRI-POPROX/poprox-storage/pull/203) |
| [**poprox-web**](https://github.com/CCRI-POPROX/poprox-web) | Mobile API endpoints; an interactive entity search/rating interface; survey redirection for experiment recruitment. | [Mobile API](https://github.com/CCRI-POPROX/poprox-web/pull/65) · [Entity page](https://github.com/CCRI-POPROX/poprox-web/pull/143) · [Survey flow](https://github.com/CCRI-POPROX/poprox-web/pull/148) |
| [**poprox-recommender**](https://github.com/CCRI-POPROX/poprox-recommender) | Reciprocal Rank Fusion, duplicate-safe newsletter assembly, personalized preview-image pipeline, Top News pipeline, and impression filtering. | [RRF](https://github.com/CCRI-POPROX/poprox-recommender/pull/123) · [No duplicates](https://github.com/CCRI-POPROX/poprox-recommender/pull/115) · [Image pipeline](https://github.com/CCRI-POPROX/poprox-recommender/pull/180) · [Top News](https://github.com/CCRI-POPROX/poprox-recommender/pull/266) |
| [**poprox-concepts**](https://github.com/CCRI-POPROX/poprox-concepts) | Shared domain models for study experiences, user-profile entities, and impressed articles. | [Experience model](https://github.com/CCRI-POPROX/poprox-concepts/pull/58) · [Profile entities](https://github.com/CCRI-POPROX/poprox-concepts/pull/69) · [Impressed articles](https://github.com/CCRI-POPROX/poprox-concepts/pull/91) |
| **Platform integration / exports** | Supported cross-repository workflows used by the POPROX platform, including database-to-Parquet/S3 article-package exports and experiment infrastructure. | [Platform export support](https://github.com/CCRI-POPROX/poprox-storage/pull/167) · [Experiment assignment safeguards](https://github.com/CCRI-POPROX/poprox-storage/pull/203) |

The POPROX work also includes **LLM-based post-ranking** of existing news candidates, with validation and deterministic fallbacks; **PIXU** image personalization; and ongoing **entity-aware personalization** research. [See more authored PRs](https://github.com/pulls?q=is%3Apr+author%3AMahamudul42+org%3ACCRI-POPROX).

*POPROX is a team effort. The links above document specific changes I contributed; they do not imply sole ownership of the platform. The standalone `poprox-platform` repository was not available for direct verification, so the platform-integration row links to related merged work instead.*

## Selected work

| Project | What I worked on | Links |
| --- | --- | --- |
| **PIXU — Personalized News Images** | CLIP-based image personalization and evaluation in a live news newsletter. Research deployment: 163 users and 5,567 deliveries over five weeks. | [Code](https://github.com/Mahamudul42/pixu) |
| **POPROX Entity-Aware Newsletter Experiment** | Research implementation with matched control/treatment ranking pipelines, NRMS and preference signals, entity-aware fusion, and constrained assembly of 15 unique newsletter articles. Ongoing study; results pending. | [Code](https://github.com/mahamudul4/poprox-entity-recommender) |
| **POPROX Newsletter Experiments** | Newsletter layouts and interface prototypes for personalized news experiences. | [Code](https://github.com/Mahamudul42/poprox_newsletter) |
| **ReviewInn** | Founder-led community/review platform using PostgreSQL, Redis, Celery, and Docker. | [Website](https://reviewinn.com/) |
| **ResearchAR** | Research-paper and collaborator discovery using Next.js, Django, and PostgreSQL. | [Website](https://researchar.com/) |
| **PersonaInn** | Interactive recommender-system explainers and ranking prototypes. | [Code](https://github.com/mahamudul4/personainn) · [Website](https://personainn.com/) |

> Some research and product code is private or part of collaborative projects. Public links above point to available code or project sites; they are not all complete, standalone deployments.

## Technologies I work with

**Languages:** Python · Java · C/C++ · SQL  
**Backend & infrastructure:** Django · REST APIs · PostgreSQL · Redis · Celery · Docker · Linux · Git  
**ML & data:** PyTorch · scikit-learn · Transformers · CLIP · Pandas · NumPy  
**Methods:** recommendation and ranking · A/B testing · randomized field studies · offline/online evaluation

## Selected research

- **Teaching Recommenders to Listen:** Bidirectional Natural-Language Control for Personalized News — *ACM RecSys 2026 Doctoral Symposium*.
- **PIXU: Personalized News Article Image Selection** — *ACM RecSys 2026 BEYOND Workshop*.
- **[Entity-Aware Newsletter Personalization](https://github.com/mahamudul4/poprox-entity-recommender)** — Ongoing IRB-approved study with shared control/treatment pipeline logic. The treatment adds rated people, organizations, and places to ranking and newsletter section selection; recruitment underway and results pending.

I care about evaluation beyond offline scores: measuring the behavior of real systems, understanding user experience, and documenting when a result is exploratory or not statistically significant.

## Let's connect

I’m interested in **software engineering, applied ML, and research collaborations**—especially projects where strong engineering makes intelligent systems more dependable and useful.

**[Personal Website](https://mahamudul.pp.ua/)** · **[LinkedIn](https://www.linkedin.com/in/mahamudul-m/)** · **[Google Scholar](https://scholar.google.com/citations?user=_Jit0HQAAAAJ)** · **[Email](mailto:hasan181@umn.edu)**

**Other GitHub account:** [@mahamudul4](https://github.com/mahamudul4) · [Facebook](https://www.facebook.com/mahamudul.m/) · Research platform: [POPROX](https://poprox.ai/)
