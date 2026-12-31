# C Akshay Kumar

**AI & Data Science undergraduate | Software engineering | Applied machine learning**

[Professional portfolio](https://akshaykumar1505.github.io/) · [LinkedIn](https://www.linkedin.com/in/akshaykumar-chilamakuru-089915321)

I'm pursuing B.Tech in AI & Data Science at Amrita Vishwa Vidyapeetham, Bengaluru, alongside the BS in Data Science and Applications at IIT Madras. I enjoy building software, investigating real bugs and validating changes through tests. I'm seeking software engineering, Python and AI/ML internships in India.

## Open-source contributions

**8 upstream PRs merged across 4 projects · 4 official release credits.** AI tools were used during development and testing. The changes were reviewed by maintainers and include regression coverage.

| Contribution | Technical impact | Verification |
| --- | --- | --- |
| [Free Model Aggregator #99](https://github.com/AryanPatelx/free-model-aggregator/pull/99) | Corrected multiline Server-Sent Events parsing across three API streaming converters; retained upstream error handling. | Maintainer verified build and 177 passing tests. |
| [Free Model Aggregator #105](https://github.com/AryanPatelx/free-model-aggregator/pull/105) | Preserved multiple Gemini response candidates, indexes, finish reasons and individual tool calls. | 180 local tests passed; upstream CI succeeded. |
| [Armillary #61](https://github.com/draarivpatel-ui/armillary/pull/61) | Kept image/PDF tool results reference-only while preserving text and metadata. Maintainer extended nested-media coverage. | 274 local Rust adapter tests passed; one pre-existing Linux failure reproduced upstream. Shipped in [v0.1.5](https://github.com/draarivpatel-ui/armillary/releases/tag/v0.1.5). |
| [Armillary #63](https://github.com/draarivpatel-ui/armillary/pull/63) | Collaborated with the maintainer to recover messages still held by another live source after file shortening. Contributed the initial fix and regression tests; maintainer revised the final design. | Five checks passed. Credited in [v0.1.6](https://github.com/draarivpatel-ui/armillary/releases/tag/v0.1.6); the separate non-prefix rewrite case was addressed in [#129](https://github.com/draarivpatel-ui/armillary/pull/129). |
| [Free Model Aggregator #121](https://github.com/AryanPatelx/free-model-aggregator/pull/121) | Added bounded half-open provider/model circuit-breaker recovery with single-probe reservations, preserving streaming hedging and legacy state compatibility. | 224 local tests passed; upstream CI succeeded. Credited in [v0.5.0](https://github.com/AryanPatelx/free-model-aggregator/releases/tag/v0.5.0). |
| [Research Agent Skills #2137](https://github.com/KalarisLabs/research-agent-skills/pull/2137) | Deferred optional pandas imports so both bulk RNA-seq CLI tools show help without pandas; added regression tests and preserved the fix on upstream re-import. | 1,780 local tests passed, 13 skipped, 14 subtests passed. Maintainer verified the fix and merged it; issue #2080 closed. |
| [Armillary #129](https://github.com/draarivpatel-ui/armillary/pull/129) | Guarded shared session history against conflicting non-growing rewrites while allowing unrelated sessions and valid updates; added Rust regression coverage. | 321 local archive tests passed, one existing test ignored; all seven upstream CI jobs passed. Merged Dec 30, 2026; credited in [v0.1.10](https://github.com/draarivpatel-ui/armillary/releases/tag/v0.1.10). |
| [sphinx-click #170](https://github.com/click-contrib/sphinx-click/pull/170) | Activated Click and AsyncClick contexts during lazy command discovery, preserving cleanup on success and failure. | 180 local tests passed, Ruff, mypy and strict Sphinx HTML build passed; maintainer approved and merged Dec 30, 2026. |

**Under review:** [Supervision #3397](https://github.com/roboflow/supervision/pull/3397), [sphinx-click #168](https://github.com/click-contrib/sphinx-click/pull/168).

### Reproducible ML experiments

[scikit-learn #9008](https://github.com/scikit-learn/scikit-learn/issues/9008): shared a benchmark investigating FeatureUnion branch caching. In one larger synthetic experiment (6,000 samples, 300 features, 3-fold cross-validation), nested pipeline caching reduced elapsed time from **214.26 s to 79.11 s**, with identical cross-validation scores. A smaller experiment was slower with caching. Native support is still under discussion, not merged.

## Selected projects

| Project | What I built |
| --- | --- |
| **VaaniBridge: Offline Hinglish Speech Intelligence** | Local prototype for Hindi-English speech to English transcripts, with speaker labels, timestamps and a Streamlit review/download interface. |
| **Vehicle Detection and Multi-Object Tracking** | YOLO/DETR experiments and DeepSORT tracking; 2,427 video frames processed with persistent IDs. |
| **Waste Classification using Deep Learning** | Computer-vision experiments for waste-sorting image classification. |
| **ResQCorridor: Emergency Green Corridor** | Team hackathon prototype connecting dispatcher, ambulance and traffic police workflows using simulated data. |

Explore the [technical case studies and role-specific resumes](https://akshaykumar1505.github.io/) for details.

## Technical skills

- **Languages:** Python, Java, C, SQL
- **ML and data:** scikit-learn, PyTorch, OpenCV, NumPy, pandas, model evaluation
- **Software tools:** Git, GitHub, Streamlit, automated regression testing

I value reproducible results, clear documentation and constructive maintainer feedback.
