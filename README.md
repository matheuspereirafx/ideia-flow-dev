![Ideaflow Dev Banner](./banner-dev.svg)

<div align="center">
  # 🚀 Ideaflow Dev — Framework de Desenvolvimento
  
  **O pipeline definitivo de engenharia para transformar especificações em código Rails de alta performance, sem sair do terminal.**

  [![Ruby on Rails](https://img.shields.io/badge/Rails-D30001?style=for-the-badge&logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
  [![Claude AI](https://img.shields.io/badge/Claude_Code-7575FF?style=for-the-badge&logo=anthropic&logoColor=white)](https://anthropic.com/)
  [![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

  <p align="center">
    <a href="#-o-que-é">O que é?</a> •
    <a href="#-fluxo-completo">Workflow</a> •
    <a href="#-agentes">Agentes</a> •
    <a href="#-instalação">Instalação</a> •
    <a href="#-integração">Integração</a>
  </p>
</div>

---

## ✨ O que é o Ideaflow Dev?

O **Ideaflow Dev** é um conjunto de agentes de IA especializados que guiam todo o ciclo de vida de uma aplicação (com foco em **Ruby on Rails**). Ele atua desde a definição da stack técnica até a revisão final de segurança e qualidade.

Cada agente possui uma responsabilidade única e consome os *outputs* dos agentes anteriores, garantindo que o contexto do projeto nunca se perca.

**Stack Padrão Recomendada:**
* **Backend:** Ruby on Rails + PostgreSQL
* **Frontend:** StimulusJS + SCSS
* **Assets:** Cloudinary

---

## 🔄 Fluxo Completo de Desenvolvimento

O pipeline segue uma ordem lógica de engenharia de software para garantir que o código seja escrito apenas após uma especificação sólida:

1.  **Docs Iniciais:** Inputs vindo do *Ideaflow Business* (Validação).
2.  **Spec Completa:** Orquestração de stack, banco de dados e UX.
3.  **Contextualização:** Geração do `CLAUDE.md` para alinhar a IA ao projeto.
4.  **Agilidade:** Criação de Epics e User Stories (INVEST).
5.  **Qualidade:** Planejamento de testes (QA) e geração de Seeds realistas.
6.  **Review:** Revisão técnica e de segurança antes do merge.

---

## 🤖 Agentes e Comandos

### 🏗️ Especificação (Architect Level)
| Comando | Função | Output Principal |
| :--- | :--- | :--- |
| `/workflow-spec-completa` | Orquestra todo o pipeline de spec em sequência. | Documentação completa |
| `/agente-spec-tecnica` | Define plataforma, stack, auth e priorização MoSCoW. | `spec-tecnica.md` |
| `/agente-arquitetura-navegacao` | Mapeia telas e fluxos com diagramas Mermaid. | `arquitetura-navegacao.md` |
| `/agente-banco-dados` | Modela o banco (PostgreSQL) e gera migrations Rails. | `schema.md` + `schema.xml` |
| `/agente-prd` | Consolida o PRD técnico e institucional (Word/Markdown). | `prd.md` |
| `/agente-revisor-arquitetura` | Auditoria de segurança (OWASP) e consistência técnica. | `security-review.md` |

### 💻 Desenvolvimento (Lead Dev Level)
| Comando | Função | Output Principal |
| :--- | :--- | :--- |
| `/agente-sm` | Scrum Master: gera Backlog, Epics e User Stories. | `stories.md` |
| `/agente-qa` | Planeja a cobertura e gera código RSpec (Unit/Request/System). | `qa-plan.md` + Specs |
| `/agente-seeds` | Cria dados realistas, idempotentes e coerentes. | `db/seeds.rb` |
| `/agente-code-review` | Revisor sênior: foca em N+1, Segurança e Refatoração. | `review.md` |

---

## 📦 Instalação e Setup

### Pré-requisitos
* Node.js v20+
* Claude Code instalado
* Projeto Rails inicializado

### Configuração
```bash
# 1. Clone o repositório do framework
git clone [https://github.com/matheuspereirafx/ideaflow-dev.git](https://github.com/matheuspereirafx/ideaflow-dev.git)

# 2. Entre na pasta do seu projeto de destino
cd meu-projeto-rails

# 3. Copie as "skills" dos agentes para o seu projeto
cp -r /caminho/ideaflow-dev/.claude/skills .claude/

# 4. Importe os outputs do Ideaflow Business (se houver)
mkdir docs
cp /caminho/ideaflow/output/*.md docs/

# 5. Inicie o fluxo
claude
> /workflow-spec-completa
```

---

## 🗂️ Estrutura de Pastas Gerada

```text
meu-projeto-rails/
├── .claude/
│   ├── CLAUDE.md              # Contexto global autogerado
│   └── skills/                # Inteligência dos agentes
├── docs/                      # Documentação técnica viva
│   ├── spec-tecnica.md
│   ├── ux.md
│   ├── schema.xml             # Importe em [kitt.lewagon.com/db](https://kitt.lewagon.com/db)
│   └── code-review/           # Histórico de revisões
├── db/
│   └── seeds.rb               # Seeds inteligentes
└── spec/                      # Testes automatizados (QA)
```

---

## 💡 Integração com Ideaflow (Business)

Este framework é a continuação direta do **Ideaflow Business**. Enquanto um valida a dor do mercado e o modelo de negócio, o **Ideaflow Dev** transforma essa validação em uma aplicação pronta para produção.

> **Ideaflow (Validação)** → `docs/ideia.md` → **Ideaflow Dev (Código)**

---

## 🤝 Contribuindo

Este projeto segue a licença MIT. Sinta-se à vontade para propor novos agentes ou melhorias nas *skills* atuais via Pull Request.

---

<div align="center">
  <p>Idealizado e desenvolvido por <a href="https://github.com/matheuspereirafx">Matheus Pereira</a></p>
  
  <p>
    <a href="https://github.com/matheuspereirafx">
      <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
  </p>
</div>

