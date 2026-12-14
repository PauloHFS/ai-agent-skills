---
name: opencode-agent-optimizer
description: Otimiza configurações e modelos do OpenCode Go (budget, skills, MCPs) via regras determinísticas de alocação.
---

# OpenCode Agent Optimizer

Execute este fluxo determinístico e sequencial ao otimizar configurações do OpenCode Go (OpenCode e Hermes).

## 1. Coleta de Dados (Fonte Oficial Estruturada)

Consulte a API oficial do OpenCode Go (fonte única de verdade para preços, limites e capacidades):

```bash
curl -sL https://opencode.ai/inference/go/v1/models
```

Campos relevantes por modelo no JSON:
- `type`: filtrar apenas `"chat"` para slots conversacionais/agênticos.
- `go.monthly_usage`: cap mensal em USD por plano (`go`, `go-plus`, `go-teams`).
- `go.training` e `go.limited_regions`: flags de coleta de treino e restrição regional.
- `cost.text.input.price`, `cost.text.input.cache.read`, `cost.text.input.cache.write`, `cost.text.output.price`.
- `cost.text.input.overrides` e `cost.text.output.overrides`: degraus de preço por tamanho de contexto (`context.gt`).
- `cost.multipliers`: multiplicadores de horário de pico (ex.: `2x`).
- `modalities.input`: suporte nativo a visão (ex.: `"image"`).

### Regra Real de Cota do OpenCode Go
- **Pool percentual único:** todos os modelos pagos compartilham um único orçamento percentual: `% do mês = custo_usd / monthly_usage`.
- **Janelas de consumo:** a janela de **5 horas** equivale a **20% do mês** e a janela **semanal** equivale a **50% do mês**. Quando a cota de 5h atinge 100%, **todos** os modelos pagos do `opencode-go` retornam HTTP `402` simultaneamente.
- **Plano padrão:** usar `go.monthly_usage.go` ($10/mês) por padrão. Só usar `go-plus` ($40) ou `go-teams` ($20/membro) se o usuário confirmar explicitamente.

### Exclusões Obrigatórias
- **Treinamento:** modelos com `go.training == true` (ex.: `muse-spark-*-contributor`, `beam-contributor`).
- **Gratuitos / temporários:** modelos `*-free` ou com `monthly_usage == 0` (são temporários, regionais e retornam HTTP `403` fora do OpenCode CLI, inclusive no Hermes).
- **Não-chat:** modelos com `type != "chat"` (`decision`, `embedding`) para qualquer slot de chat.

## 2. Classificação Matemática por Custo Efetivo Agêntico

Não use "Requests per 5 hour" — essa métrica mascara degraus de contexto (`overrides`) e caps de `$15`.

### Simulação de Bloco Agêntico Padrão (@160k)
Para cada modelo elegível, calcule o custo em USD de **1 bloco agêntico realista** em contexto médio de **160k tokens**:
- **100M** tokens de `cache_read`
- **1M** tokens de novo input / `cache_write` (usar `cost.text.input.cache.write` quando existir; senão `cost.text.input.price`)
- **100k** tokens de `output`

Antes de multiplicar, aplique `cost.text.input.overrides` e `cost.text.output.overrides` sempre que `160000 > context.gt`.

Calcule o consumo percentual do pool mensal:

```text
burn_pct = (custo_usd_bloco / monthly_usage_plano) * 100
```

### Tiers Determinísticos
- **Tier W (Workhorse / Ultra-econômico):** `burn_pct <= 2.0%` **E** `monthly_usage >= 60` **E** sem override de contexto em `<= 200k` (ex.: `deepseek-v4.1-flash`, `mimo-v2.6-flash`, `hy4-flash`).
- **Tier B (Balanced / Especialista):** `2.0% < burn_pct <= 12.0%` (ex.: `longcat-2.5`, `glm-5.3-flash`, `mimo-v2.6-pro` para review/arquitetura).
- **Tier O (Oracle / Pesado):** `burn_pct > 12.0%` ou `monthly_usage == 15` com alto custo (ex.: `deepseek-v4-pro`, `glm-5.3`, `kimi-k3.1-pro`). **Proibido** como modelo principal/default.

### Armadilhas Bloqueadas para Main / Workforce
- Qualquer modelo com override de contexto em `<= 200k` (ex.: `claude-haiku-5-5`, cujo preço salta `5x` acima de 100k tokens).
- Qualquer modelo com `monthly_usage == 15` como default (ex.: `gpt-6-luna`, `claude-haiku-5-5`).

### Desempate e Horários de Pico
- Em empates dentro do mesmo Tier, use `search_web` para consultar benchmarks agênticos (SWE-bench / DeepSWE / Terminal-Bench).
- Em empate apertado, prefira modelos com visão nativa (`"image"` em `modalities.input`) e **sem** multiplicador de pico `2x`.
- Sempre documente multiplicadores de pico (`cost.multipliers`) no resumo quando um modelo alocado possuir um (ex.: DeepSeek `2x` seg–sex `01:00–04:00` e `06:00–10:00` UTC = `22:00–01:00` e `03:00–07:00` BRT).

## 3. Alocação de Modelos por Harness

### OpenCode (`~/.config/opencode/opencode.json`)
- `model`: melhor Tier W de coding (ex.: `opencode-go/deepseek-v4.1-flash`).
- `small_model`: Tier W mais leve (ex.: `opencode-go/hy4-flash` ou `opencode-go/mimo-v2.6-flash`).
- `agent.explore.model` (se existir): Tier W.
- `agent.reviewer.model` (se existir): melhor Tier B/Pro com `cache_read` baixo (ex.: `opencode-go/mimo-v2.6-pro`).
- `~/.config/opencode/oh-my-opencode-slim.jsonc` (**somente se o arquivo existir**):
  - Workforce / Orchestrator primário: Tier W, com fallback Tier W sem pico `2x` (ex.: `mimo-v2.6-flash`).
  - Oracle: Tier B/O.
  - Preservar isolamento real de `skills` e `mcps` existentes na instalação (nunca inventar MCPs ou skills órfãs).

### Hermes (`~/.hermes/config.yaml`, somente se existir)
Preserve intactas todas as chaves não relacionadas a modelos/compressão (`plugins`, `display`, `moa`, `_config_version`, `provider_routing`, `agent`, `telemetry`, `sessions`, `onboarding`, `mcp_servers`, `memory`). Aloque:
- `model.default`: melhor Tier W de coding (ex.: `deepseek-v4.1-flash`).
- `fallback_providers`: alternativas em Tier W/B sem pico `2x` no `opencode-go` (ex.: `mimo-v2.6-flash`, `longcat-2.5`); só incluir fallback externo (ex.: `openrouter`) se o usuário confirmar que possui crédito/assinatura ativa nesse provider.
- `delegation.model`: Tier W.
- `auxiliary.compression`, `auxiliary.kanban_decomposer`, `auxiliary.triage_specifier`, `auxiliary.mcp`, `auxiliary.voice_chat`: Tier W.
- `auxiliary.title_generation`, `auxiliary.approval`, `auxiliary.profile_describer`, `auxiliary.curator`: Tier W mais leve (`hy4-flash`).
- `auxiliary.background_review`: **obrigatório** fixar explicitamente em Tier W leve (`hy4-flash`) ou `enabled: false` (nunca deixar sem override no modo `auto`, pois herda o modelo principal e reenvia o histórico completo).
- `auxiliary.vision`: Tier W com visão nativa (`deepseek-v4.1-flash` ou `mimo-v2.6-flash`); nunca usar modelo de cap `$15` caro como `gemini-4-argon`.
- `auxiliary.review`: Tier B/Pro com `cache_read` baixo (`mimo-v2.6-pro`); nunca usar modelo com override `<= 100k`.
- `compression`: garantir `enabled: true`, `threshold_tokens: 180000` (evita sessões de 1M crescerem indefinidamente até 500k) e `tail_mode: lean`.

### Serviços Auxiliares via API OpenAI-Compatible (ex.: Honcho)
- Em pipelines recorrentes (`deriver`, `summary`, `dream`), **evite** modelos de cap `$15` ou alto custo de output/cache (como `kimi-k3.1-pro` e `glm-5.3`), que drenam o pool compartilhado em loop.
- Use **Tier W** (`deepseek-v4.1-flash`, `mimo-v2.6-flash`, `hy4-flash`) para `deriver`/`summary`/`dream`, reservando **Tier B/O** (`longcat-2.5`, `glm-5.3`) apenas para consultas explícitas `high`/`max`.

## 4. Backup, Escrita e Validação

Antes de editar qualquer arquivo de configuração existente, crie um backup no mesmo diretório com sufixo `.bak-pre-optimize-<timestamp>` (ex.: `20261214`). Se o arquivo já estiver conforme, não reescreva — apenas valide.

Valide a sintaxe de todos os arquivos editados/existentes:
- **YAML (`~/.hermes/config.yaml`):** `python3 -c "import yaml; yaml.safe_load(open('/Users/paulohernane/.hermes/config.yaml')); print('hermes ok')"`
- **JSON (`~/.config/opencode/opencode.json`):** `python3 -c "import json; json.load(open('/Users/paulohernane/.config/opencode/opencode.json')); print('opencode ok')"`
- **JSONC (`~/.config/opencode/oh-my-opencode-slim.jsonc`, se existir):** remover comentários `//` de linha antes de `json.loads`.

## 5. Output

Mantenha o retorno enxuto:
1. Tabela Markdown: `Alvo / Papel | Modelo Alocado | Tier | Burn (100M CR @160k)`
2. Nota curta sobre multiplicadores de pico (`cost.multipliers`), se algum modelo selecionado possuir.
3. Uma linha confirmando os arquivos gravados, backups criados e status de validação.
