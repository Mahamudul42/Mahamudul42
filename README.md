<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Mahamudul Hasan — CS PhD Candidate, Software Engineer, and Applied ML Researcher at GroupLens Research, University of Minnesota" src="./assets/header-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://mahamudul.pp.ua/"><strong>Portfolio</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://scholar.google.com/citations?user=_Jit0HQAAAAJ"><strong>Google Scholar</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/mahamudul-m/"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3AMahamudul42+org%3ACCRI-POPROX&type=pullrequests"><strong>POPROX PRs</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:hasan181@umn.edu"><strong>hasan181@umn.edu</strong></a>
</p>

---

I build and study recommender systems that people can talk to: systems where readers say what they want in their own words, and the system acts on it and reports back on what changed.

I am a PhD candidate in Computer Science at the University of Minnesota Twin Cities, advised by Joseph A. Konstan at [GroupLens Research](https://grouplens.org/). I work on [POPROX](https://poprox.ai/) (an NSF-funded personalized news platform) and [MovieLens](https://movielens.org/), building backend services, ranking pipelines, and randomized field experiments with real users. Before Minnesota, I spent seven years teaching computer science at East West University in Dhaka.

If you are interested in my work or would like to collaborate on recommender systems, applied ML, or backend engineering, feel free to reach out at [hasan181@umn.edu](mailto:hasan181@umn.edu).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/loop-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/loop-light.svg" />
    <img alt="How my engineering and research connect across POPROX: Preference Input, Storage and Data, Ranking and Models, and Live Field Studies" src="./assets/loop-light.svg" width="100%" />
  </picture>
</p>

### Selected Research & Engineering

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://poprox.ai/">POPROX Platform Engineering</a></strong><br/>
      <sub>NSF-funded news personalization platform · GroupLens</sub><br/><br/>
      I work across POPROX's storage schemas, web APIs, domain models, and recommendation pipelines. Contributions include Reciprocal Rank Fusion, duplicate-safe newsletter assembly, LLM post-ranking with deterministic fallbacks, experiment opt-out safeguards, and Parquet/S3 dataset exports.<br/><br/>
      <strong>64 pull requests authored (41 merged)</strong> across POPROX.<br/>
      <a href="https://github.com/search?q=is%3Apr+author%3AMahamudul42+org%3ACCRI-POPROX&type=pullrequests">Browse authored PRs</a> · <a href="https://poprox.ai/">Platform site</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://movielens.org/">MovieLens: LLM Discovery &amp; Platform Engineering</a></strong><br/>
      <sub>Live movie recommender · Java/Play, Angular, Python, MySQL</sub><br/><br/>
      Building a natural-language movie explorer inside MovieLens combining dense catalog retrieval (BGE embeddings over ML-25M), LLM reranking and explanations, and blinded-arm evaluation, alongside ML-25M simulation studies on how preference-fit explanations transfer to downstream training feedback.<br/><br/>
      Also contribute to platform operations: frontpage study recruitment banners, fail-closed email consent and notification opt-out fixes, a resumable bulk-invite CLI, and SQL cohort queries.<br/>
      <a href="https://movielens.org/">movielens.org</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Mahamudul42/pixu">PIXU: Personalized News Images</a></strong><br/>
      <sub>CLIP-based visual preference modeling · Live field deployment</sub><br/><br/>
      A post-ranker that learns a reader's visual preferences from click history and picks one preview image per article without changing article order. Reached <strong>68.1% accuracy (AUC 0.783)</strong> on MIND-Large versus 35.7% for popularity and 63.0% for the best classical baseline.<br/><br/>
      Deployed on POPROX for five weeks across <strong>163 users and 5,567 deliveries</strong>.<br/>
      <a href="https://github.com/Mahamudul42/pixu">Repository</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Mahamudul42/earn">EARN</a> &amp; <a href="https://github.com/mahamudul4/poprox-entity-recommender">Entity-Aware News</a></strong><br/>
      <sub>Preference elicitation &amp; multi-signal ranking</sub><br/><br/>
      <strong>EARN</strong> is a study platform where readers write open-ended feedback on personalized newsletters under three prompting conditions, scored on a five-dimension actionability rubric. The <strong>entity-aware recommender</strong> combines NRMS click scores, topic ratings, article feedback, and entity preferences via reliability-weighted RRF into 15-article newsletters.<br/><br/>
      <a href="https://github.com/Mahamudul42/earn">EARN code</a> · <a href="https://github.com/mahamudul4/poprox-entity-recommender">Entity recommender</a> · <a href="https://github.com/Mahamudul42/poprox_newsletter">Newsletter prototypes</a>
    </td>
  </tr>
</table>

<details>
<summary><strong>Selected merged pull requests on CCRI-POPROX</strong></summary>
<br/>

| Repository | Areas I worked on | Merged PRs |
| --- | --- | --- |
| [**poprox-recommender**](https://github.com/CCRI-POPROX/poprox-recommender) | Reciprocal Rank Fusion, duplicate-safe newsletter assembly, personalized image pipeline, Top News pipeline, impression filtering | [#115](https://github.com/CCRI-POPROX/poprox-recommender/pull/115) · [#123](https://github.com/CCRI-POPROX/poprox-recommender/pull/123) · [#180](https://github.com/CCRI-POPROX/poprox-recommender/pull/180) · [#266](https://github.com/CCRI-POPROX/poprox-recommender/pull/266) |
| [**poprox-storage**](https://github.com/CCRI-POPROX/poprox-storage) | Preview-image and entity database schemas, experiment opt-out safeguards, Parquet/S3 article-package exports | [#73](https://github.com/CCRI-POPROX/poprox-storage/pull/73) · [#151](https://github.com/CCRI-POPROX/poprox-storage/pull/151) · [#167](https://github.com/CCRI-POPROX/poprox-storage/pull/167) · [#203](https://github.com/CCRI-POPROX/poprox-storage/pull/203) |
| [**poprox-web**](https://github.com/CCRI-POPROX/poprox-web) | Mobile API endpoints, interactive entity search and rating page, survey redirect flows for experiment recruitment | [#65](https://github.com/CCRI-POPROX/poprox-web/pull/65) · [#143](https://github.com/CCRI-POPROX/poprox-web/pull/143) · [#148](https://github.com/CCRI-POPROX/poprox-web/pull/148) |
| [**poprox-concepts**](https://github.com/CCRI-POPROX/poprox-concepts) | Shared domain models for study experiences, user-profile entities, and impressed articles | [#58](https://github.com/CCRI-POPROX/poprox-concepts/pull/58) · [#69](https://github.com/CCRI-POPROX/poprox-concepts/pull/69) · [#91](https://github.com/CCRI-POPROX/poprox-concepts/pull/91) |

<sub>POPROX is a collaborative GroupLens effort; the links above highlight specific changes I contributed.</sub>

</details>

### Independent Products

- **[ReviewInn](https://reviewinn.com/)** — Community review platform with interest- and follow-based discovery (PostgreSQL, Redis, Celery, Docker).
- **[ResearchAR](https://researchar.com/)** — Paper and collaborator discovery built on OpenAlex metadata (Next.js, Django, PostgreSQL).
- **[PersonaInn](https://personainn.com/)** — Interactive explainers and prototypes for BM25, BPR, two-tower retrieval, MMR, and IPS ([Code](https://github.com/mahamudul4/personainn)).

### Publications

- **Designing HCAI Field Experiment Research Platforms: The POPROX News Experience** — K. Higley, R. Burke, M. D. Ekstrand, D. Kluver, B. Knijnenburg, E. Malthouse, **M. Hasan**, M. Iqbal, S. Parajuli, A. Satwani, Z. Sristy, R. Sun, and J. A. Konstan, *International Journal of Human-Computer Interaction*, 2027
- **Teaching Recommenders to Listen: Bidirectional Natural-Language Control for Personalized News** — *ACM RecSys 2026 Doctoral Symposium*
- **PIXU: Personalized News Article Image Selection** — **M. Hasan**, D. Kluver, B. Knijnenburg, and J. A. Konstan, *ACM RecSys 2026 BEYOND Workshop*

### Stack & Methods

<table width="100%">
  <tr>
    <td width="22%"><strong>Languages</strong></td>
    <td width="78%">Python, Java, C/C++, TypeScript, SQL</td>
  </tr>
  <tr>
    <td><strong>Backend &amp; Data</strong></td>
    <td>Django, Play Framework, Angular, Next.js, REST APIs, PostgreSQL, MySQL, Redis, Celery, Docker, Parquet / S3, Linux</td>
  </tr>
  <tr>
    <td><strong>ML &amp; Ranking</strong></td>
    <td>PyTorch, Transformers, BGE / dense retrieval, CLIP, LLM post-ranking, scikit-learn, Pandas, NumPy</td>
  </tr>
  <tr>
    <td><strong>Evaluation</strong></td>
    <td>Offline ranking metrics, A/B testing, randomized field studies, user-study rubrics</td>
  </tr>
</table>

---

<sub>Also on GitHub as <a href="https://github.com/mahamudul4">@mahamudul4</a> · More about my research and teaching at <a href="https://mahamudul.pp.ua/">mahamudul.pp.ua</a></sub>
