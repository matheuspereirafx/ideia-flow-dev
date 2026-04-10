![Ideaflow Dev Banner](./banner-dev.svg)

# Ideaflow Dev — Framework de Desenvolvimento

> Pipeline completo de especificação e desenvolvimento para aplicações Rails.
> Da spec técnica ao código revisado, sem sair do terminal.

---

## O que é isso?

Um conjunto de agentes de IA especializados que guiam todo o ciclo de desenvolvimento de uma aplicação Rails ou outro tipo de aplicacao  — desde a definição da stack até a revisão de código. Cada agente tem uma responsabilidade específica e usa os outputs dos anteriores como contexto.

**Stack padrão:** Ruby on Rails + PostgreSQL + Stimulus + SCSS + Cloudinary

---

## Pré-requisitos

- [Node.js](https://nodejs.org) v20+
- [Claude Code](https://claude.ai/code) instalado
- Projeto Rails inicializado
- Outputs do [Ideaflow](https://github.com/matheuspereirafx/ideaflow) copiados para `docs/`

---

## Instalação

```bash
# Clone o repositório
git clone https://github.com/matheuspereirafx/ideaflow-dev.git

# Entre na pasta do seu projeto Rails
cd meu-projeto-rails

# Copia os agentes para o projeto
cp -r /caminho/ideaflow-dev/.claude/skills .claude/

# Copia os outputs do Ideaflow (validação de ideia)
mkdir docs
cp /caminho/ideaflow/output/*.md docs/

# Abre o Claude Code
claude
```

---

## Fluxo Completo

```
[docs/ copiados do Ideaflow]
        ↓
/workflow-spec-completa     ← orquestra toda a spec em sequência
        ↓
/agente-sm                  ← epics + user stories
        ↓
/agente-qa → PLANEJAR       ← plano de testes completo
        ↓
/agente-seeds               ← dados de desenvolvimento
        ↓
[desenvolve feature por feature]
        ↓
/agente-qa → GERAR          ← código RSpec do teste
/agente-code-review         ← revisão de qualidade e segurança
```

---

## Agentes de Especificação

### `/workflow-spec-completa`
**Orquestrador do pipeline completo de especificação.**

Chama todos os agentes em sequência com confirmação entre cada etapa. Use quando quiser rodar a spec inteira de uma vez.

```bash
claude
/workflow-spec-completa
```

Executa em ordem:
1. `/agente-spec-tecnica`
2. `/agente-arquitetura-navegacao` → `/agente-ux-fluxo` (automático)
3. `/agente-analise-wireframe` (opcional)
4. `/agente-banco-dados`
5. `/skill-gerar-claude-md`
6. `/agente-prd` → `/agente-revisor-arquitetura` (automático)

---

### `/agente-spec-tecnica`
**Define plataforma, stack e funcionalidades do sistema.**

Lê `docs/ideia.md` e `docs/mvp.md`. Faz perguntas sobre:
- Onde o sistema roda (web, mobile, PWA, nativo)
- Valida a stack Rails ou propõe alternativas conforme o tipo de sistema
- Define autenticação, storage, integrações, infra
- Prioriza funcionalidades em MoSCoW (Must/Should/Could/Won't)
- Define perfis de acesso e permissões

**Output:** `docs/spec-tecnica.md`

---

### `/agente-arquitetura-navegacao`
**Mapeia todas as telas e fluxos de navegação.**

Lê `docs/spec-tecnica.md`. Gera:
- Diagrama de navegação em Mermaid
- Tabela de telas com objetivo e ação primária por perfil
- Fluxos críticos (caminho feliz + erro)
- Decisões de navegação justificadas

Ao finalizar, ativa `/agente-ux-fluxo` automaticamente.

**Output:** `docs/arquitetura-navegacao.md`

---

### `/agente-ux-fluxo`
**Decisões de UX por tela.**

Ativado automaticamente pelo agente de navegação. Define:
- Hierarquia visual de cada tela crítica
- Contagem de cliques para ação principal
- Posicionamento de elementos (web e mobile)
- Estados de cada tela (vazio, carregando, erro, sucesso)
- Micro-interações críticas
- Regras globais de UX do projeto

**Output:** `docs/ux.md`

---

### `/agente-analise-wireframe`
**Analisa wireframes comparando com as regras de UX do projeto.**

Você passa as imagens dos wireframes e o agente analisa:
- Hierarquia visual vs objetivo da tela
- Contagem de cliques
- Comparação com regras do `ux.md`
- Problemas priorizados em 🔴 Crítico / 🟡 Importante / 🟢 Melhoria
- Sugestão concreta para cada problema

```bash
/agente-analise-wireframe
# → arraste as imagens no terminal do Claude Code
```

**Output:** Feedback em texto no chat

---

### `/agente-banco-dados`
**Arquiteto de banco de dados.**

Lê `docs/spec-tecnica.md`, `docs/arquitetura-navegacao.md` e `docs/ux.md`. Define:
- Entidades e atributos com tipos PostgreSQL corretos
- Relacionamentos (1:N, N:N, 1:1, polimórfico)
- `dependent:` para cada `has_many`
- Índices de performance e unique constraints
- Soft delete onde necessário
- Migrations Rails completas

Gera o XML no padrão kitt.lewagon — importe em [kitt.lewagon.com/db](https://kitt.lewagon.com/db) para visualizar o ERD interativo.

**Output:** `docs/schema.md` + `docs/schema.xml` + migrations Rails

---

### `/skill-gerar-claude-md`
**Gera ou atualiza o `.claude/CLAUDE.md` com contexto completo do projeto.**

Lê todos os docs disponíveis e consolida em um único arquivo que o Claude Code lê automaticamente em toda sessão. Se o arquivo já existir, detecta o que mudou e atualiza apenas as seções relevantes.

**O `.claude/CLAUDE.md` contém:**
- Problema, solução e persona
- Stack completa com justificativas
- Schema do banco resumido
- Perfis de acesso e permissões
- Fluxos críticos de navegação
- Regras de UX do projeto
- Funcionalidades priorizadas
- Decisões técnicas
- Convenções de código e git

**Output:** `.claude/CLAUDE.md`

---

### `/agente-prd`
**Gera o PRD completo do sistema.**

Lê todos os docs + `.claude/CLAUDE.md`. Identifica gaps, faz perguntas e gera três documentos:

- `docs/resumo-executivo-prd.md` — síntese de 1 página
- `docs/prd.md` — PRD completo com 13 seções
- `docs/prd.docx` — versão Word institucional para stakeholders

Ao finalizar, ativa `/agente-revisor-arquitetura` automaticamente.

---

### `/agente-revisor-arquitetura`
**Programador sênior especialista em cibersegurança e arquitetura.**

Ativado automaticamente pelo `/agente-prd`. Revisa toda a especificação em 6 camadas:

| Camada | O que revisa |
|--------|-------------|
| 🔐 Segurança | OWASP Top 10, autenticação, autorização, LGPD |
| 🗄️ Banco | Integridade referencial, índices, performance |
| 🏗️ Arquitetura | SPOF, acoplamento, escalabilidade, observabilidade |
| ⚙️ Stack | Dependências, configurações críticas, infra |
| 🎨 UX | Fluxos sensíveis, exposição de dados, feedback |
| 📋 Consistência | Contradições entre documentos, gaps de spec |

Classifica cada achado em 🔴 Crítico / 🟠 Alto / 🟡 Médio / 🟢 Baixo.
Problemas críticos bloqueiam o avanço para desenvolvimento.

**Output:** `docs/security-review.md` + checklist de correções

---

## Agentes de Desenvolvimento

### `/agente-sm`
**Scrum Master e gestor ágil.**

Lê `docs/prd.md`, `docs/spec-tecnica.md` e `docs/schema.md`. Segue os princípios do Scrum:
- Organiza funcionalidades em **Epics** temáticos
- Gera **User Stories** no formato "Como... Quero... Para que..."
- Aplica critérios **INVEST** (Independente, Negociável, Valiosa, Estimável, Small, Testável)
- Define **critérios de aceitação** claros e binários para cada story
- Cobre caminho feliz + erro + edge case
- Define **Definition of Ready** e **Definition of Done**
- Mapeia dependências entre stories
- Gera backlog priorizado

**Output:** `docs/stories.md`

```markdown
### US-1-03: Criar novo post

**Como** usuário autenticado
**Quero** criar um novo post com título e conteúdo
**Para que** eu possa publicar meu conteúdo na plataforma

**Critérios de Aceitação:**
- [ ] CA1: Post com título e conteúdo válidos é criado e usuário é redirecionado
- [ ] CA2: Post sem título mostra erro "Título é obrigatório"
- [ ] CA3: Post com título duplicado mostra erro de unicidade
```

---

### `/agente-qa`
**Engenheiro de qualidade — dois modos de operação.**

#### Modo PLANEJAR
Analisa o projeto e documenta todos os testes necessários organizados por camada:

**Unitário (Model Specs)** — validações, relacionamentos, escopos, callbacks
**Integração (Request Specs)** — autenticação, autorização, CRUD completo
**Sistema (System Specs)** — fluxos completos no browser

Cada teste recebe um código único:
- `U-USER-001` → unitário, model User, teste 001
- `R-POSTS-023` → request, recurso Posts, teste 023
- `S-AUTH-001` → sistema, fluxo de auth, teste 001

**Output:** `docs/qa-plan.md` + checklist de cobertura

#### Modo GERAR
Gera o código RSpec de um teste específico informado pelo usuário:

```bash
/agente-qa
# → escolhe GERAR
# → informa: U-USER-001
# → recebe o código RSpec completo
```

**Output:** código RSpec no chat para salvar no arquivo correspondente

---

### `/agente-seeds`
**Gera dados de desenvolvimento realistas.**

Lê `docs/schema.md` e `db/schema.rb`. Cria um `db/seeds.rb` com:
- Usuário fixo por perfil de acesso com credenciais previsíveis
- Dados realistas e coerentes com o domínio do sistema
- Ordem de criação respeitando FKs e relacionamentos
- Idempotência — pode rodar múltiplas vezes sem duplicar
- Resumo no terminal com credenciais criadas

```bash
/agente-seeds
rails db:seed

# Output no terminal:
# ✅ Seeds concluídos!
# • Users:  5 (admin@app.com / password123)
# • Posts:  10
# • Comments: 28
```

**Output:** `db/seeds.rb`

---

### `/agente-code-review`
**Revisor de código Rails sênior.**

Você indica o arquivo e ele analisa em 4 camadas:

**Qualidade geral:**
- Métodos com mais de 10 linhas → extração
- Condicionais aninhadas → guard clauses
- Código morto, duplicação, nomes genéricos
- Convenções Rails (fat model, thin controller, RESTful)
- Aderência às convenções definidas no `CLAUDE.md`

**Segurança:**
- IDOR — busca sem verificar ownership
- Mass assignment — `permit!` ou campos sensíveis expostos
- SQL injection — interpolação em queries
- Exposição de dados sensíveis

**Performance:**
- N+1 queries em loops
- Queries sem `limit` em listagens grandes
- Callbacks pesados que deveriam ser background jobs

**Testes:**
- Comportamentos implementados sem teste correspondente

Cada achado tem código atual + código refatorado + razão da mudança.

```bash
/agente-code-review
# → "Qual arquivo quer revisar?"
# → app/models/user.rb
# → analisa e gera o relatório
```

**Output:** `docs/code-review/[arquivo]-review.md`

---

## Estrutura de Pastas

```
meu-projeto-rails/
├── .claude/
│   ├── CLAUDE.md              ← contexto do projeto (gerado automaticamente)
│   └── skills/
│       ├── workflow-spec-completa/
│       ├── agente-spec-tecnica/
│       ├── agente-arquitetura-navegacao/
│       ├── agente-ux-fluxo/
│       ├── agente-analise-wireframe/
│       ├── agente-banco-dados/
│       ├── skill-gerar-claude-md/
│       ├── agente-prd/
│       ├── agente-revisor-arquitetura/
│       ├── agente-sm/
│       ├── agente-qa/
│       ├── agente-seeds/
│       └── agente-code-review/
├── docs/
│   ├── ideia.md               ← do Ideaflow
│   ├── pesquisa-mercado.md    ← do Ideaflow
│   ├── mvp.md                 ← do Ideaflow
│   ├── spec-tecnica.md        ← gerado pelo agente-spec-tecnica
│   ├── arquitetura-navegacao.md
│   ├── ux.md
│   ├── schema.md
│   ├── schema.xml             ← importar em kitt.lewagon.com/db
│   ├── prd.md
│   ├── prd.docx
│   ├── resumo-executivo-prd.md
│   ├── security-review.md
│   ├── stories.md
│   ├── qa-plan.md
│   └── code-review/
│       └── [arquivo]-review.md
├── db/
│   └── seeds.rb               ← gerado pelo agente-seeds
└── spec/                      ← testes gerados pelo agente-qa
    ├── models/
    ├── requests/
    └── system/
```

---

## Comandos Rápidos

| Comando | Quando usar |
|---------|------------|
| `/workflow-spec-completa` | Início do projeto — roda toda a spec |
| `/agente-spec-tecnica` | Definir stack e funcionalidades |
| `/agente-arquitetura-navegacao` | Mapear telas e fluxos |
| `/agente-analise-wireframe` | Revisar wireframes com olhar de UX |
| `/agente-banco-dados` | Modelar o banco de dados |
| `/skill-gerar-claude-md` | Atualizar contexto do projeto |
| `/agente-prd` | Gerar documentação institucional |
| `/agente-revisor-arquitetura` | Revisar segurança antes de codar |
| `/agente-sm` | Gerar epics e user stories |
| `/agente-qa` | Planejar e gerar testes RSpec |
| `/agente-seeds` | Gerar dados de desenvolvimento |
| `/agente-code-review` | Revisar qualidade de um arquivo |

---

## Integração com Ideaflow

Este framework é a continuação do [Ideaflow](https://github.com/matheuspereirafx/ideaflow) — o pipeline de validação de ideias de negócio.

```
Ideaflow (validação)          Ideaflow Dev (desenvolvimento)
├── /agente-ideia        →    docs/ideia.md
├── /pesquisa-mercado    →    docs/pesquisa-mercado.md
├── /agente-estrategia   →    (contexto)
├── /agente-financeiro   →    (contexto)
├── /agente-mvp          →    docs/mvp.md
└── /skill-plano-negocio →    (contexto)
                                      ↓
                         /workflow-spec-completa
                         [pipeline de desenvolvimento]
```

---

## Licença

MIT — use, modifique e distribua livremente.

<div align="center">
  <p>Desenvolvido com ♥ por <a href="https://github.com/matheuspereirafx">Matheus Pereira</a></p>
  
  <p>
    <a href="https://github.com/matheuspereirafx">
      <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
  </p>
</div>

