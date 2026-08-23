---
name: agentic-qa
description: Agentic QA & E2E testing skill for user persona emulation, bug discovery, workflow validation, issue triage, parallel fixes, and PR reviews. Use when setting up agentic QA, creating test personas/stories, running automated user emulation tests, or triaging and fixing QA-discovered issues.
---

# Agentic QA & E2E Testing Skill

Skill especializada em emulação de usuários (personas), discovery de bugs, validação de fluxos de navegação e triagem/resolução autônoma de issues em repositórios.

---

## 1. Arquitetura de Contexto e Diretórios

Para executar a suíte de testes de forma determinística e combinatória ($N \text{ personas} \times M \text{ stories}$), organize o repositório na seguinte estrutura:

```text
.agentic-qa/
├── framework.md           # Regras globais de teste, asserções e logging
├── product/               # Documentação de contexto e regras de negócio
│   └── <feature>.md       # Ex: search.md, checkout.md, auth.md
├── stories/               # Casos de uso e roteiros de navegação declarativos
│   └── <workflow>.md      # Ex: search.md, checkout-flow.md
└── personas/              # Perfis de emulação estruturados
    └── <persona>.yaml     # Ex: default.yaml, dona_maria.yaml
```

### Inicialização e Scaffold
Ao preparar um projeto para Agentic QA:
1. Verifique se `.agentic-qa/` existe no repositório.
2. Caso não exista, crie o diretório e os arquivos base (`framework.md`, `product/`, `stories/`, `personas/`).
3. Crie ao menos uma persona padrão (`personas/default.yaml`) e um workflow inicial (`stories/smoke.md`).

---

## 2. Padrão de Schemas (YAML vs Markdown)

* **`.md` (Comportamento e Contexto):** Usado exclusivamente para documentação de produto (`product/`), roteiros de navegação (`stories/`) e frameworks de execução (`framework.md`).
* **`.yaml` (Estado e Parâmetros):** Usado obrigatoriamente para personas (`personas/`). Elimina desvios de padrão (*pattern drift*) e mapeia parâmetros diretamente para chamadas de ferramentas de browser.

### Schema Padrão de Persona (`personas/<nome>.yaml`)

```yaml
persona:
  # Identity / Context
  name: "Nome da Persona"
  bio: "Descrição breve de perfil, senioridade técnica e contexto."
  disability: null # null | color_blind_deuteranopia | color_blind_protanopia | low_vision

  # Geo / Region
  locale:
    language: "pt-BR"
    region: "BR"
    currency: "BRL"
    date_format: "DD/MM/YYYY"
    timezone: "America/Sao_Paulo"

  # Technical Environment
  device:
    type: "mobile" # mobile | tablet | desktop
    model: "Samsung Galaxy A32"
    os: "Android 12"
  network:
    profile: "3G" # offline | 2G | 3G | 4G | broadband
    download_mbps: 1.5
    upload_mbps: 0.5
    latency_ms: 150
  viewport:
    width: 360
    height: 800

  # Navigation Guidance
  network_tolerance:
    max_load_ms: 8000
    on_timeout: "retry_once" # retry_once | fail | wait
    max_retries: 1

  # Behavioral Limits
  patience:
    retries: 2 # Tentativas antes de desistir do fluxo
    timeout: 6000 # Tempo máximo aceito de espera por recursos (ms)
```

---

## 3. Pipeline de Execução do Agente

### Fase 1: Discovery & Emulação (QA Agent)

1. **Configuração de Ambiente:**
   * Ler `personas/<persona>.yaml`.
   * Inicializar a ferramenta de automação (Playwright / Puppeteer / Browser Agent).
   * Configurar `viewport`, `locale`, `timezone`, emulação de rede (*throttling*) e filtros de acessibilidade conforme especificado no YAML.

2. **Execução do Roteiro:**
   * Carregar `product/<feature>.md` como contexto de regras de negócio.
   * Executar o fluxo descrito em `stories/<workflow>.md` respeitando as limitações comportamentais da persona (tolerância de rede, timeouts, tentativas de retry).

3. **Registro de Falhas (Issue Creation):**
   * Ao detectar falhas visuais, erros de console, bloqueios de usabilidade ou timeouts estourados:
   * Validar deduplicação antes de reportar.
   * Abrir issue no GitHub/GitLab com o template:
     * **Título:** `[QA Persona: <Nome>] <Descrição concisa da falha>`
     * **Contexto:** Persona utilizada, Device, Rede, Viewport.
     * **URL / Rota:** Link da tela afetada.
     * **Step-by-Step de Reprodução:** Passos determinísticos para replicar o erro.
     * **Comportamento Esperado vs. Obtido:** Logs de erro, status code ou prints.

---

### Fase 2: Triagem e Resolução (Engineering & Review Agents)

1. **Engenheiro Frontend (Análise):**
   * Varrer issues abertas geradas na Fase 1.
   * Cruzar o step-by-step com a codebase do repositório.
   * Adicionar comentário técnico na issue propondo a causa raiz, estratégia de fix e trade-offs.

2. **Subagentes Paralelos de Fix (PR Spawning):**
   * Instanciar subagentes em paralelo para cada issue analisada.
   * Se o grau de confiança da correção for alto: aplicar fix no código, validar testes unitários/E2E e abrir Pull Request referenciando a issue (`Fixes #<id>`).
   * Se o grau de confiança for baixo ou inconsistente: comentar `wontfix` com a justificativa técnica.

3. **Reviewer Agent (Auditoria e Pré-Aprovação):**
   * Analisar os diffs das PRs geradas.
   * Validar breaking changes, cobertura de testes e aderência às regras do repositório.
   * Adicionar comentários de revisão e pré-aprovar (`LGTM`) ou solicitar ajustes.
   * Encaminhar casos duvidosos para triagem manual humana.
