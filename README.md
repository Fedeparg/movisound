# MoviSound

**MoviSound** is a multimodal AI platform that automatically analyzes classroom recordings and gives teachers structured, explainable feedback on their teaching practice.

It was developed as the applied system behind my doctoral thesis at the University of Murcia (2026, awarded Summa Cum Laude).

---

## The problem it solves

Traditional teaching practice evaluation depends on human observers sitting in classrooms. This approach is expensive, hard to scale, and introduces subjectivity that makes longitudinal comparison unreliable. MoviSound replaces that process with an automated pipeline that processes audio and video recordings and returns structured metrics through a web interface.

## How it works

The platform ingests classroom recordings through a REST API and routes them across a set of independent microservices, each responsible for a specific analysis stage:

- **Speech recognition** via Whisper (OpenAI) for full audio transcription
- **Speaker diarization** to separate teacher and student voice segments
- **Paralinguistic feature extraction**: pace, intonation, pauses, volume dynamics
- **Teaching practice classification** using fine-tuned BERT models trained on labeled classroom data
- **Explainability layer** via SHAP, so teachers understand which acoustic and linguistic patterns drove each classification

Results are aggregated and surfaced through a web dashboard. The entire pipeline runs asynchronously using Celery task queues with Redis as the broker.

## Architecture

Each component runs as an isolated Docker container. The orchestration layer handles job routing, retries, and result persistence. The frontend communicates exclusively through a FastAPI gateway.

Key tech: Python, FastAPI, Docker, Celery, Redis, Whisper, BERT (HuggingFace Transformers), SHAP, FAISS, PostgreSQL.

## Access

The platform is deployed at [movisound.inf.um.es](https://movisound.inf.um.es) and is hosted by the University of Murcia's research infrastructure. Access requires institutional credentials and is restricted to research collaborators. I no longer have the ability to grant access to external parties.

**This repository does not contain the platform source code.** It exists as a public-facing reference for the project. For technical detail, see the publications below or visit the project page on my website.

## Research Publications

The methodology behind MoviSound was developed and validated across three peer-reviewed papers published in JCR-indexed journals:

**1. Audio Features in Education: A Systematic Review of Computational Applications and Research Gaps**
*Applied Sciences, Jun 2025 — First Author*
[doi.org/10.3390/app15126911](https://www.mdpi.com/2076-3417/15/12/6911)

**2. Exploring AI Techniques for Generalizable Teaching Practice Identification**
*IEEE Access, Sep 2024 — First Author*
[ieeexplore.ieee.org/document/10670386](https://ieeexplore.ieee.org/document/10670386)

**3. Explaining Teacher Interventions in SRS-Based Classrooms**
*IEEE Access, Dec 2025 — First Author*
[ieeexplore.ieee.org/document/11282905](https://ieeexplore.ieee.org/document/11282905)

## More

Full project write-up including architecture diagram, platform demo video, and thesis PDF download:
[fpardo.net/projects/phd](https://fpardo.net/projects/phd)
