# Hi, I'm Nobi

I'm an AI engineer in Dhaka (UTC+6). I take LLM systems from the first client call to a running deployment: scoping, system design, building and shipping. I'm working toward forward deployed and AI infrastructure roles.

**Now:** Jr. IT Executive at Alder Urban Development (remote), building [AURA](https://github.com/Adaptive-Intelligence-Research-Lab/AURA) at the Adaptive Intelligence Research Lab, which I founded, and taking Poridhi's Forward Deployed Engineering track.

## How I work

At Join Venture AI I led Q-Bit Coders, a 14-person cross-functional team. I ran client engagements end to end: discovery calls in English, scope and budget, system design, delivery and handoff. I led the AI work on $250K+ of client projects.

- **Deterministic first.** Rules and checks make the decision. The LLM explains or fills gaps, its output is validated, and a template takes over when it fails.
- **Work within the client's limits.** The ACORD extractor runs offline and on-premise, because the forms are confidential.
- **Keep a person in the loop.** Low-confidence results go to human review, not straight into a record.

## Client work

**[ACORD extractor](https://github.com/Nobi004/accord25_extractor)** · Python, Tesseract, EasyOCR, Streamlit\
Offline, on-premise document AI for an insurance client's confidential ACORD 25 and 101 forms. OCR plus rules turn dense, checkbox-heavy scans into 13 schema-validated JSON fields.

**Voice Mind** · Django, FAISS, OpenAI, Gemini, AWS EC2\
A RAG voice assistant with 1,000+ installs. Doctors, other specialists and QA tested its answers. Closed source.

## Open source and products

**[AURA](https://github.com/Adaptive-Intelligence-Research-Lab/AURA)** · Python 3.11, asyncio, Pydantic\
An offline-first agent runtime: event bus, capability registry, policy governance with an audit trail, and a DAG scheduler with retries. v0.2.1, 309 tests, zero mypy errors.

**[Driftgate](https://github.com/Nobi004/driftgate)** · Go\
A zero-dependency CLI for LLM prompt regression testing, aimed at air-gapped and regulated teams. YAML suites, Anthropic, Groq and Ollama, CI-ready.

**[FormDesk](https://github.com/Nobi004/ai-connect)** · Python MCP server, React\
A visitor's own AI reads scanned forms through 5 MCP tools, with an approval card before a record is saved. CI tests it and deploys the Docker image.

**[SentraPulse](https://github.com/Nobi004/SentraPulse)** · TypeScript, Express, MongoDB\
API monitoring where detection is deterministic and the LLM only explains alerts. 57 backend and 12 frontend tests in CI.

**[CareerOS](https://careeros-seven-eta.vercel.app)** · Next.js, FastAPI\
An AI job-search workspace for South Asian tech job seekers, released through GitHub Actions with OIDC deployment.

## Research

Two IEEE conference papers: attention-guided insulator fault detection (ICEESI 2026) and UNet image colorization (NCIM 2025).

## Contact

[LinkedIn](https://www.linkedin.com/in/nobi004) · [Portfolio](https://mahamudunnobi.vercel.app) · mdmnb435@gmail.com
