![Ideaflow Dev Banner](./banner-dev.svg)
<div align="center">
  # 🚀 Ideaflow Dev — Development Framework
  
  **The definitive engineering pipeline to transform specifications into high-performance Rails code, directly from your terminal.**

  [![Ruby on Rails](https://img.shields.io/badge/Rails-D30001?style=for-the-badge&logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
  [![Claude AI](https://img.shields.io/badge/Claude_Code-7575FF?style=for-the-badge&logo=anthropic&logoColor=white)](https://anthropic.com/)
  [![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

  <p align="center">
    <a href="#-what-is-it">Overview</a> •
    <a href="#-full-workflow">Workflow</a> •
    <a href="#-agents--commands">Agents</a> •
    <a href="#-installation--setup">Setup</a> •
    <a href="#-ideaflow-business-integration">Integration</a>
  </p>
</div>

---

## ✨ What is Ideaflow Dev?

**Ideaflow Dev** is a suite of specialized AI agents designed to guide the entire Software Development Life Cycle (SDLC), with a primary focus on **Ruby on Rails**. It bridges the gap between raw ideas and production-ready code, covering everything from tech stack definition to security auditing and code review.

Each agent has a specific responsibility and consumes the *outputs* of previous agents, ensuring that project context is never lost during the development process.

**Recommended Default Stack:**
* **Backend:** Ruby on Rails + PostgreSQL
* **Frontend:** StimulusJS + SCSS
* **Assets/Storage:** Cloudinary

---

## 🔄 Full Development Workflow

The pipeline follows a logical software engineering sequence to ensure code is only written after a solid specification is in place:

1.  **Initial Docs:** Inputs sourced from *Ideaflow Business* (Validation phase).
2.  **Full Spec:** Orchestration of tech stack, database modeling, and UX flows.
3.  **Contextualization:** Automatic generation of `CLAUDE.md` to align AI with the project.
4.  **Agile Management:** Creation of Epics and User Stories using **INVEST** principles.
5.  **Quality Assurance:** QA planning and generation of realistic, idempotent Seeds.
6.  **Security Review:** Senior-level architectural and security audit before merging.

---

## 🤖 Agents & Commands

### 🏗️ Specification (Architect Level)
| Command | Function | Primary Output |
| :--- | :--- | :--- |
| `/workflow-spec-completa` | Orchestrates the entire specification pipeline. | Full Documentation |
| `/agente-spec-tecnica` | Defines platform, stack, auth, and MoSCoW prioritization. | `spec-tecnica.md` |
| `/agente-arquitetura-navegacao` | Maps screens and flows using Mermaid diagrams. | `navigation.md` |
| `/agente-banco-dados` | Models the DB (PostgreSQL) and generates Rails migrations. | `schema.md` + `schema.xml` |
| `/agente-prd` | Consolidates Technical and Institutional PRDs. | `prd.md` |
| `/agente-revisor-arquitetura` | OWASP security audit and architectural consistency check. | `security-review.md` |

### 💻 Development (Lead Dev Level)
| Command | Function | Primary Output |
| :--- | :--- | :--- |
| `/agente-sm` | Scrum Master: Generates Backlog, Epics, and User Stories. | `stories.md` |
| `/agente-qa` | Plans coverage and generates RSpec code (Unit/Request/System). | `qa-plan.md` + Specs |
| `/agente-seeds` | Creates realistic, domain-coherent, and idempotent data. | `db/seeds.rb` |
| `/agente-code-review` | Senior Review: Focuses on N+1, security, and refactoring. | `review.md` |

---

## 📦 Installation & Setup

### Prerequisites
* Node.js v20+
* Claude Code installed
* Initialized Rails project

### Configuration
```bash
# 1. Clone the framework repository
git clone [https://github.com/matheuspereirafx/ideaflow-dev.git](https://github.com/matheuspereirafx/ideaflow-dev.git)

# 2. Enter your target Rails project directory
cd my-rails-project

# 3. Copy the agent "skills" to your project
cp -r /path/to/ideaflow-dev/.claude/skills .claude/

# 4. Import Ideaflow Business outputs (if applicable)
mkdir docs
cp /path/to/ideaflow/output/*.md docs/

# 5. Start the workflow
claude
> /workflow-spec-completa
```

---

## 🗂️ Generated Folder Structure

```text
my-rails-project/
├── .claude/
│   ├── CLAUDE.md              # Auto-generated global project context
│   └── skills/                # Agent intelligence and logic
├── docs/                      # Living technical documentation
│   ├── spec-tecnica.md
│   ├── ux.md
│   ├── schema.xml             # Import at [kitt.lewagon.com/db](https://kitt.lewagon.com/db)
│   └── code-review/           # Historical review logs
├── db/
│   └── seeds.rb               # Intelligent development seeds
└── spec/                      # Automated tests (QA generated)
```

---

## 💡 Ideaflow Business Integration

This framework is the direct continuation of **Ideaflow Business** — a business validation pipeline. While the Business phase validates market pain and business models, **Ideaflow Dev** transforms that validation into a production-ready application.

> **Ideaflow (Validation)** → `docs/ideia.md` → **Ideaflow Dev (Code)**

---

## 🤝 Contributing

This project is licensed under the MIT License. Feel free to propose new agents or improvements to current skills via Pull Requests.

---

<div align="center">
  <p>Envisioned and developed by <a href="https://github.com/matheuspereirafx">Matheus Pereira</a></p>
  
  <p>
    <a href="https://github.com/matheuspereirafx">
      <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
  </p>
</div>

