# MoviSound

**MoviSound** is a speech and LLM platform that turns classroom recordings into feedback for teachers. A teacher uploads the audio of a class and gets back the transcript, who spoke when, how the session was structured, the questions their students asked, and a summary and suggestions written by a language model hosted on the lab's own server.

I built it as the applied part of my PhD in Computer Science (AI) at the University of Murcia (2026, Cum Laude).

---

## The problem it solves

Getting feedback on how you teach usually takes a trained observer sitting in the room, so most teachers get very little, and what they get depends on who was watching. MoviSound gives teachers that feedback from recordings of their own classes, without going through anyone else.

## How it works

- **Web app:** Django, with live progress over WebSockets, behind Caddy; accounts and report records live in PostgreSQL.
- **Hand-off:** a Celery worker copies each upload into MongoDB and starts a run on the FastAPI analysis service.
- **Analysis:** speaker diarization (pyannote), transcription (Whisper), paralinguistic features from who speaks when, a teaching-method classifier (lecture, group work or a student response system) and a fine-tuned multilingual DeBERTa that labels teacher interventions.
- **Shared GPUs:** a Redis GPU lock runs one recording at a time on a shared GPU server, and every step is published to Kafka so the web app shows progress while the analysis runs.
- **Language model:** served locally with Ollama, it writes the class summary and the feedback for the teacher. Its prompts keep students anonymous.
- **Operations:** every component runs in Docker, and failures alert the admins by email.

## Access

The platform runs at [movisound.inf.um.es](https://movisound.inf.um.es) with accounts approved by the admins.

**This repository does not contain the platform source code**, which is private. The demo video, the architecture diagram and the thesis are on the project page.

## Research publications

The methodology behind MoviSound was developed and validated in three peer-reviewed papers:

**1. Audio Features in Education: A Systematic Review of Computational Applications and Research Gaps**
*Applied Sciences, Jun 2025 - First author*
[doi.org/10.3390/app15126911](https://www.mdpi.com/2076-3417/15/12/6911)

**2. Exploring AI Techniques for Generalizable Teaching Practice Identification**
*IEEE Access, Sep 2024 - First author*
[ieeexplore.ieee.org/document/10670386](https://ieeexplore.ieee.org/document/10670386)

**3. Explaining Teacher Interventions in SRS-Based Classrooms: A Classification Approach With BERT and Paralinguistic Cues**
*IEEE Access, Dec 2025 - First author*
[ieeexplore.ieee.org/document/11282905](https://ieeexplore.ieee.org/document/11282905)

## More

Architecture diagram, platform demo video and thesis PDF: [fpardo.net/projects/phd](https://fpardo.net/projects/phd)
