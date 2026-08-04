<img src="banner.png" alt="Banner" width="100%" />

<h1>Hey 👋 I'm Usman — I build LLM systems that can prove what they did</h1>

Most LLM failures aren't intelligence failures, they're **honesty failures**: the model says it read the file, the agent says the feature is wired up, the eval says things improved, the memory says it remembers. None of those claims came with evidence. I build the machinery that makes them checkable.

## 🔭 The thesis

**Verification-first LLM development.** Every layer of an LLM system makes claims — about what reached the model, what the pipeline actually did, what "done" means, what a result proves. I build small, sharp tools where every one of those claims carries a receipt:

| | verifies | | status |
|---|---|---|---|
| **[dummybot](https://github.com/Sicatho/dummybot)** | what your pipeline **feeds the model** | A scripted LLM test double with prompt assertions — most real LLM bugs are *feed* bugs, and a return-only mock can't see them. Zero deps. `pip install dummybot` | designed + built |
| **[provenmap](https://github.com/Sicatho/provenmap)** | what deserves to be called **done** | A project map where DONE is computed from evidence, never filed — "connected" must be grep-proven, and agent-inflated progress has nowhere to hide. Zero deps. `pip install provenmap` | designed + built |
| **[provenmem](https://github.com/Sicatho/memvault)** | what your app actually **remembers** | Durable, provenanced memory for LLM apps: explicit gated writes, typed memories with supersession, and budgeted recall packets with receipts. The context window is a cache, not a database. Zero deps. `pip install provenmem` | designed + built |
| **honest-eval** | what an eval result can honestly **claim** | Fair baselines, negative controls, ceiling tiers that are supposed to fail, and claim boundaries stamped into every report. | in design |

**About that status column.** It uses provenmap's own four axes — *designed / built / connected / verified* — and I hold these packages to them. Every one is designed and built (contracts written down, adversarially reviewed, tested, CI green across Linux and Windows on three Python versions). **None is connected or verified yet**: the standalone packages are not yet integrated into a production or external workflow, and no live production run has proven them. (The disciplines they encode *are* in use inside Ticos — these packaged extractions are what hasn't been integrated.) They're sharp v0.1 libraries, not battle-tested dependencies, and I'd rather say so than let a green badge imply otherwise. Verification is in process.

The disciplines they encode come from the internals of **Ticos** — a local-first LLM runtime I'm building around a deliberately small frozen model, where every run must end in an answer, a receipt-cited refusal, or a typed fault. Silence is structurally impossible. It goes public when it's ready; the tools ship as they earn it.

## ⚙️ How I build

I direct AI coding agents under an adversarial verification regime: contract tests authored *before* implementation, every change attacked by independent review lenses before it lands, and progress tracked by evidence rather than assertion (provenmap exists because I refused to let my own tooling tell me flattering lies). The scarce skill isn't writing code faster anymore — it's building verification that can't be fooled by confident machines, including your own.

## 🧰 Stack

**LLM systems:** local-first (Ollama, llama.cpp-class small models), OpenAI-compatible APIs, RAG & embeddings, deterministic eval harnesses, MCP · **Core:** Python (stdlib-first — every published package has zero runtime dependencies), SQLite, pytest + hypothesis, GitHub Actions

**Before LLMs:** full-stack web — React/Next.js, Angular, Node/NestJS, Python/FastAPI, Postgres/MongoDB, Docker/K8s, AWS/GCP/Azure. I still build the web parts when a system needs a face.

## 📫 Reach me

Open to LLM reliability and agent-infrastructure work — reach me here on GitHub.
