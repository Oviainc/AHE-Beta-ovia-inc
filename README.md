> Fork reference note: this repository is a fork of [Curry09/AHE-Beta](https://github.com/Curry09/AHE-Beta). OVIA additions are this README header and the About metadata only; the code is unchanged from the fork point. Credit stays with the upstream authors. Licence: MIT (see LICENSE).

# AHE-Beta, on the OVIA shelf

![Ovia Inc — AHE-Beta harness evolution diagram: user-driven evaluation, team-based modification, and requirement-driven selection](assets/harness-evolution-en-light.svg)

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

AHE-Beta is a requirement-centered loop for evolving coding agent harnesses around a fixed base model. A user simulator works with the harness over multiple turns and files evidence-backed requirements as issues. A team of agents (Triage, Architect, PM, and Developers, delivered through OpenAgents) turns those issues into general fixes, and a change merges only when it resolves a verified requirement. On the held-out tasks reported in the upstream results, pass@1 rises from 21.9% to 33.3% with 40.8% fewer tokens.

The fit with our work runs in four directions. For AI agents, the harness is the layer we tune on every deployment, and this is a working method for improving that layer against requirements instead of benchmark scores. For context engineering, the loop treats requirements, session evidence, and review packages as curated context that decides what changes. For BI and data, the evaluation workflow produces scored runs, traces, and usage records that can be read and compared. For virtual production, the pattern of a team of specialised agents turning admitted requirements into reviewed pull requests is the same shape as a production pipeline that builds, checks, and ships work in stages.

## Story

AHE-Beta grows out of the Agentic Harness Engineering line and answers a weakness its authors name in earlier harness evolution methods: a single evolver patching one failure at a time, accepting changes by benchmark score, ends up with narrow patches and benchmark-specific local optima. The Beta design brings ordinary engineering practice into the loop instead. Simulated users raise requirements, with the evidence attached. Triage filters what is invalid or task-specific, the Architect consolidates related issues by root cause into an RFC, the PM mines needs that no single user stated, and Developers implement the fix. Selection is requirement-driven: benchmarks evaluate the result afterwards and never decide what merges.

The fork sits in the collection as the reference point for requirement-driven harness change. Harness adaptation is work that renews with every model generation, and the checkpoint this project offers, a verified requirement with an evidence package, is stricter and more portable than a score delta. We evaluate the offline demo, the U1 experiment path, and the independent Harbor evaluation workflow from this snapshot, and we read its results tables as the upstream team's own reported numbers.

Upstream ships its own Chinese edition of the README: [README.zh-CN.md](README.zh-CN.md). The upstream documentation follows below, unchanged.

## Français

Note de référence du fork : ce dépôt est un fork de [Curry09/AHE-Beta](https://github.com/Curry09/AHE-Beta). Les ajouts OVIA se limitent à cet en-tête de README et aux métadonnées About ; le code est inchangé depuis le point de fork. Le crédit revient aux auteurs en amont. Licence : MIT (voir LICENSE).

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des technologies qui répondent, apprennent, créent, immergent, protègent et durent, le tout géré de bout en bout.

AHE-Beta est une boucle centrée sur les exigences pour faire évoluer les harnais d'agents de code autour d'un modèle de base fixe. Un simulateur d'utilisateurs soulève des exigences sous forme de tickets documentés ; une équipe d'agents (Triage, Architecte, PM et Développeurs) les transforme en correctifs généraux, et un changement ne fusionne que lorsqu'il résout une exigence vérifiée. Sur les tâches retenues rapportées en amont, le pass@1 passe de 21,9 % à 33,3 % avec 40,8 % de jetons en moins.

Récit : AHE-Beta répond à une faiblesse des méthodes antérieures d'évolution de harnais, où un seul évoluteur corrigeait un échec à la fois en acceptant les changements selon le score, ce qui produisait des correctifs étroits et des optimums locaux propres au benchmark. Ici, la sélection se fait par exigence vérifiée, avec un dossier de preuves, et les benchmarks n'évaluent qu'après coup. Le fork sert de référence pour l'adaptation des harnais dans notre collection : nous y évaluons la démo hors ligne, le parcours d'expérience U1 et le flux d'évaluation Harbor indépendant.

## Español

Nota de referencia del fork: este repositorio es un fork de [Curry09/AHE-Beta](https://github.com/Curry09/AHE-Beta). Las adiciones de OVIA se limitan a este encabezado de README y a los metadatos About; el código no cambia desde el punto de fork. El crédito corresponde a los autores originales. Licencia: MIT (ver LICENSE).

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquiera, en cualquier dominio: tecnología que responde, aprende, crea, sumerge, protege y perdura, todo gestionado de principio a fin.

AHE-Beta es un bucle centrado en requisitos para evolucionar arneses de agentes de código alrededor de un modelo base fijo. Un simulador de usuarios plantea requisitos como incidencias con evidencia; un equipo de agentes (Triage, Arquitecto, PM y Desarrolladores) los convierte en correcciones generales, y un cambio solo se fusiona cuando resuelve un requisito verificado. En las tareas reservadas reportadas por el proyecto original, el pass@1 sube de 21,9% a 33,3% con un 40,8% menos de tokens.

Historia: AHE-Beta responde a una debilidad de los métodos anteriores de evolución de arneses, donde un solo evolucionador corregía un fallo a la vez aceptando cambios por puntuación, lo que producía parches estrechos y óptimos locales propios del benchmark. Aquí la selección se hace por requisito verificado, con un paquete de evidencia, y los benchmarks solo evalúan después. El fork sirve como referencia para la adaptación de arneses en nuestra colección: evaluamos la demo sin conexión, la ruta de experimento U1 y el flujo de evaluación Harbor independiente.

---

# Agentic Harness Engineering Beta: Requirement-Centered Evolution of Agent Harnesses

<div align="left">

<p align="left">
  <a href="https://arxiv.org/abs/2611.24924"><img alt="Paper" src="https://img.shields.io/badge/Paper-arXiv-b31b1b.svg?logo=arxiv&logoColor=white"></a>
  <a href="https://arxiv.org/pdf/2611.24924"><img alt="PDF" src="https://img.shields.io/badge/PDF-Download-ec1c24.svg?logo=adobeacrobatreader&logoColor=white"></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg">
  <img alt="Python" src="https://img.shields.io/badge/python-%E2%89%A53.12-blue.svg">
  <img alt="Managed with uv" src="https://img.shields.io/badge/managed_with-uv-261230?logo=python&logoColor=white">
</p>

</div>

<p align="center">
  <img src="assets/paper-overview.png" alt="AHE-Beta overview: user-driven evaluation, team-based modification, and requirement-driven selection" width="100%">
</p>

**English** | [简体中文](README.zh-CN.md)

---

## 📊 Main results

- **Held-out performance:** on 38 held-out tasks with GLM-5.3-Flash, averaged over three runs, pass@1 rises from **21.9% to 33.3%** and user rating from **2.59 to 3.04** over Base Harness, with **40.8%** fewer tokens.
- **Strong baselines:** AHE-Beta exceeds Claude Code (**27.2%**), AHE (**23.7%**) and Meta-Harness (**21.1%**) in pass@1.
- **Human preference:** in a blind human A/B test, real users prefer AHE-Beta in **31 of 48 valid pairs** and rate it higher on all five dimensions.
- **Transfer:** without further evolution, pass@1 improves over Base Harness by **15.8 percentage points on GLM-5.3** and **5.3 points on DeepSeek-V4.1-Flash**.

## 🎯 Overview

**AHE-Beta** is a requirement-centered loop for evolving coding-agent harnesses around a fixed base model. Existing harness evolution methods let a single evolver patch one failure at a time and accept changes by benchmark score, which yields narrow patches and benchmark-specific local optima. AHE-Beta instead brings real-world engineering practice into the loop, which runs in three steps:

1. **User-driven evaluation.** A user simulator works with the harness over multiple turns, surfaces explicit and implicit requirements, and files evidence-backed issues.
2. **Team-based modification.** A Gitea-based team turns those issues into general fixes. Triage filters invalid and task-specific issues, Architect consolidates related issues by root cause into an RFC, PM mines unstated needs across users and sessions, and Developers implement the fix. Delivery runs through [OpenAgents](https://github.com/Curry09/OpenAgents), a multi-agent system that turns admitted requirements into reviewed pull requests.
3. **Requirement-driven selection.** A change merges only when it resolves a verified requirement and passes review with an evidence package. Benchmarks are used only for evaluation after evolution.

---

## 🚀 Quick Start

The complete experiment and evaluation workflows are documented below. Start with the offline demo to see the interaction and feedback loop without model APIs or experiment infrastructure.

## Offline demo

The offline demo uses scripted simulated users and a scripted Harness to demonstrate an interaction and its feedback. It requires no model API or experiment infrastructure. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) before running:

```bash
git clone https://github.com/Curry09/AHE-Beta.git
cd AHE-Beta
uv run --locked python backend/scripts/offline_demo.py
```

The script finishes with:

```text
Offline demo complete: scripted sessions only; no model, forge or delivery invoked.
```

To run a complete evolution experiment with models, follow the steps below.

## Run a Harness evolution experiment

Experiments are managed through `backend/scripts/experiment.py`, with a choice of local or cloud execution:

| Backend | Runtime | Repository hosting | Requirements |
| --- | --- | --- | --- |
| `local` | Local Docker | Local Gitea started automatically | Docker Engine with Compose |
| `e2b` | E2B sandbox | Your Gitea.com account | `E2B_API_KEY` and a Gitea.com token |

Both backends require model endpoints. Simulated users, the Harness and requirements agents use OpenAI-compatible APIs; OpenAgents delivery uses an Anthropic-compatible API. Select models in the experiment JSON and enter their endpoint URLs and keys in `.env.experiment`. See the [Quickstart](docs/QUICKSTART.md) for the configuration fields.

Start with the U1 example: one simulated user tries the same task each round for five rounds. The first four include feedback processing and code delivery; the final round tries the updated Harness. Run these commands from the repository root:

```bash
uv sync --locked --extra experiments
cp examples/experiment.env.example .env.experiment
chmod 600 .env.experiment

CONFIG=examples/experiments/u1-local.json
# For E2B, use:
# CONFIG=examples/experiments/u1-e2b.json

uv run --locked --extra experiments python backend/scripts/experiment.py check --config "$CONFIG" --offline
# Fill .env.experiment and confirm the configured model names, then start:
uv run --locked --extra experiments python backend/scripts/experiment.py run --config "$CONFIG" --secrets-file .env.experiment
```

`check --offline` checks the configuration and local material declarations. `run --config` then prepares materials, provisions resources and starts the experiment. Use the printed run ID to check progress (`status`), read logs (`logs`) or collect artifacts (`collect`). The [U1 walkthrough](docs/tutorials/u1-experiment.md) covers the complete workflow, expected outputs, and stop/resume operations.

### Multi-user experiments

The U4 examples provide a smaller multi-user experiment with four user sessions across two tasks over two rounds. Choose [`u4-local.json`](examples/experiments/u4-local.json) or [`u4-e2b.json`](examples/experiments/u4-e2b.json) and follow the [multi-user tutorial](docs/tutorials/multi-user-experiment.md).

For larger six-round experiments, use these E2B configurations:

| Configuration | Sessions per round | Simulated-user interaction / direct |
| --- | ---: | ---: |
| [`u8-mixed-e2b.json`](examples/experiments/u8-mixed-e2b.json) | 8 | 6 / 2 |
| [`u8-direct-e2b.json`](examples/experiments/u8-direct-e2b.json) | 8 | 0 / 8 |
| [`u16-mixed-e2b.json`](examples/experiments/u16-mixed-e2b.json) | 16 | 12 / 4 |
| [`u32-mixed-e2b.json`](examples/experiments/u32-mixed-e2b.json) | 32 | 25 / 7 |

Each configuration fixes its task packages, persona pairings and round schedule. Simulated-user sessions allow follow-up interaction; direct sessions let the Harness work autonomously after receiving the task. R1–R5 include trials, feedback processing and delivery; R6 tries the final Harness. Per-round official grading is disabled by default. See the [six-round tutorial](docs/tutorials/evolution32.md) and [task catalog](examples/tasks/evolution32/README.md) for materials and startup instructions, or the [batch tutorial](docs/tutorials/batch-experiment.md) to schedule several experiments.

## Evaluate an existing Harness

After evolution, use the independent Harbor evaluation workflow to assess the Harness on benchmark tasks. Configure it in [`evaluation.yaml`](evaluation.yaml) and launch it with `python -m evaluation`. It supports Harbor Index tasks and standard Harbor task packages on E2B.

Choose a released Harness (`v0`, `u8`, `u8-direct`, `u16` or `u32`), or an integrated agent (Claude Code, Meta-Harness or the pinned upstream AHE evolved harness). Set `user.enabled: false` for direct solving. With `true`, a simulated user participates in follow-up interaction and can ask questions or assess the response.

For the third-party AHE Messages adapter (`harnesses: [ahe]`), follow the [AHE setup](evaluation/README.md#ahe-over-anthropic-messages) and [configuration template](examples/evaluation/ahe-messages.yaml). Original agent policy is fixed; runtime code is independently verified.

Download the pinned runtime and Harness archives described in the [evaluation guide](evaluation/docs/harbor.md), then create a separate evaluation environment:

```bash
uv venv --python 3.12.13 --managed-python --seed .venv-evaluation
source .venv-evaluation/bin/activate
pip install --require-hashes -r evaluation/requirements.lock
pip install --no-deps -e ./evaluation
cp .env.example .env
```

Configure model names and endpoint URLs in `evaluation.yaml`, and enter API keys and E2B credentials in `.env`. The default configuration selects 38 tasks and two Harnesses. Start with one task and one Harness to verify your setup before expanding the run. For example, change these fields and keep the remaining settings:

```yaml
tasks: [swebenchpro-fix-file-suffix-chooser]
harnesses: [v0]
user:
  enabled: false
```

Once configured, validate, prepare and run:

```bash
python -m evaluation validate
python -m evaluation prepare
python -m evaluation run
```

`validate` checks the configuration, `prepare` prepares task and Harness materials, and `run` starts solving and grading. The run directory retains task scores, execution traces and usage records, along with interaction records when simulated users are enabled. Some tasks require an official judge model and its credentials. Task failures, infrastructure failures and judge failures are recorded separately.

This workflow evaluates the evolved Harness; its scores do not feed back into evolution. See the [evaluation guide](evaluation/docs/harbor.md) for resuming runs, viewing reports and regrading submissions.

## Documentation

| Topic | Guide |
| --- | --- |
| First local or E2B experiment | [Quickstart](docs/QUICKSTART.md) |
| Experiment configuration, task packages and credentials | [Configuration](docs/CONFIGURATION.md) |
| Six-round U8/U16/U32 experiments | [Six-round tutorial](docs/tutorials/evolution32.md) |
| Harbor evaluation setup and execution | [Evaluation guide](evaluation/docs/harbor.md) |
| Development checks and verification commands | [Verification](docs/VERIFICATION.md) |
| System architecture and design documents | [Architecture](docs/ARCHITECTURE.md) · [Specs](docs/specs/README.md) |

Further workflows cover [importing your own tasks](docs/tutorials/seed-task-import.md), [appending experiment rounds](docs/tutorials/experiment-continuation.md), [grading saved session artifacts](docs/tutorials/post-run-grading.md) and [enabling per-round assessment](docs/tutorials/evolution-feedback.md).

To participate in development, see [Contributing](CONTRIBUTING.md). Report security issues as described in [Security](SECURITY.md). Project code is [MIT licensed](LICENSE); third-party licenses and sources are documented in [THIRD_PARTY.md](THIRD_PARTY.md).
