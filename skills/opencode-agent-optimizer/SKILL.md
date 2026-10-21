---
name: opencode-agent-optimizer
description: Otimiza configurações e modelos do OpenCode Go (budget, skills, MCPs) via regras determinísticas de alocação.
---

# OpenCode Agent Optimizer

Execute este fluxo autônomo e sequencial ao atualizar a configuração do OpenCode Go:

## 1. Coleta de Dados (Limites de Request)
Identifique as cotas de "Requests per 5 hour". Cada modelo tem limite próprio (5h = 20% do limite mensal do modelo); não existe um budget global único.
1. **Prioridade 1:** Execute `opencode models opencode-go`. Ele **não retorna cotas** — serve só para validar a lista de model IDs (`opencode-go/<id>`) e descartar modelos que saíram do ar.
2. **Prioridade 2:** Use `read_url_content` em `https://opencode.ai/docs/go/#usage-limits` (ou `https://opencode.ai/go`) e leia a tabela **"Estimated requests"**.

**Escolha da tabela:** a página traz duas tabelas lado a lado (`Go` e `Go Plus`) e o texto as embaralha em uma só coluna. **Use a tabela `Go` (plano de $10/mês)** por padrão. Só use `Go Plus` se o usuário confirmar que assinou o plano de $40/mês — caso contrário a classificação sai errada.

**Sanidade:** se um modelo estiver na lista do CLI mas ausente nas tabelas (ou vice-versa), ele saiu de linha: exclua. Modelos `Free` são ilimitados mas temporários e/ou restritos a região — exclua, a cota pode sumir a qualquer momento.

## 2. Classificação Estrita de Modelos
Categorize matematicamente os modelos obtidos com base em "Requests per 5 hour":
- **Tier 1P (Premium):** < 1.000 req/5h (Maior capacidade, Altíssimo custo).
- **Tier 1E (Econômico):** >= 1.000 e <= 10.000 req/5h (Fronteira custo-benefício).
- **Tier 2V (Veloz):** > 10.000 req/5h (Baixo custo, Operacional).
*(Use `search_web` para benchmarks (ex: SWE-bench) exclusivamente em caso de empate entre modelos do mesmo Tier).*

## 3. Alocação de Agentes
- **Oracle:** 1 modelo Tier 1P.
- **Orchestrator:** 1 modelo Tier 1E primário, com 1 a 2 alternativas de Tier 1E ou Tier 2V. No `oh-my-opencode-slim.jsonc` o fallback é o **próprio array `model`** (primário primeiro) — não existe propriedade `fallback_models`.
- **Workforce (Librarian, Explorer, Designer, Fixer):** Modelos restritos ao Tier 2V.

**Exclusões em qualquer tier:** `muse-spark-*` (treina com seus prompts), modelos `*-free`/`beam-free` (temporários/regionais). São mais baratos que tudo, mas não são sustainable.

## 4. Isolamento de Contexto (Skills/MCPs)
**Atenção:** os arquétipos abaixo definem a **lógica de isolamento**, não os valores literais. Antes de configurar, verifique o que existe de fato na instalação e mapeie:
1. **MCPs:** leia `~/.config/opencode/opencode.json` e rode `list_mcp_resources`. Só liste MCPs que existam — entrada órfã (`context7`, `grep_app`, `codegraph` são exemplos de MCPs que normalmente **não** estão instalados) é peso morto e não isola nada.
2. **Skills:** confira os nomes em `~/.agents/skills/` e `~/.config/opencode/skills/`. Nunca invente nomes de skill.

Lógica a preservar:
- **Orchestrator:** acesso global, removendo só o muito específico/pesado. (`skills: ["*"]`, `mcps: ["*", "!<pesado>"]`)
- **Oracle:** só abstração, arquitetura e revisão. (`skills: ["simplify", "codebase-design", "architecture-security", "web-perf"]`, `mcps: []`)
- **Librarian:** leitura/pesquisa externa, sem edição. (`skills: []`, `mcps: ["gh_grep"]`)
- **Designer:** só front-end/UI. (`skills: ["frontend-security", "prelaunch-frontend", "revenue-centric-design"]`, `mcps: []`)
- **Explorer:** reconhecimento de código. (`skills: ["codemap", "clonedeps"]`, `mcps: []`)
- **Fixer:** implementação, teste, CI, git. (`skills: ["verification-planning", "tdd", "setup-pre-commit"]`, `mcps: ["gh_grep"]`)

## 5. Escrita e Finalização
Edite os arquivos alvo mantendo a estrutura original. Faça backup (`*.bak-pre-optimize-<timestamp>`) antes de sobrescrever. Se um arquivo já estiver conforme, **não reescreva** — valide e siga.
1. `~/.config/opencode/opencode.json`: Defina `model` global (Tier 1E) e `small_model` (Tier 2V).
2. `~/.config/opencode/oh-my-opencode-slim.jsonc`: Atualize `model` (array = primário + fallbacks), `skills` e `mcps` por agente conforme os Passos 3 e 4. `webfetch.model` também deve ser Tier 2V.

Valide as duas ao final (o `.jsonc` não pode ser lido direto pelo `json.load`):
```bash
python3 -c "
import json,re
json.loads(re.sub(r'^\s*//.*$','',open('/Users/paulohernane/.config/opencode/oh-my-opencode-slim.jsonc').read(),flags=re.M)); print('slim ok')
json.load(open('/Users/paulohernane/.config/opencode/opencode.json')); print('opencode ok')"
```

## 6. Output (CLI)
Não gere relatórios narrativos. Exiba apenas:
1. Uma tabela Markdown simples contendo: `Agente | Modelo Alocado | Tier`.
2. Uma única linha confirmando a gravação dos 2 arquivos de configuração.
