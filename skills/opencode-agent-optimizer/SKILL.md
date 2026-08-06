---
name: opencode-agent-optimizer
description: Atualiza os modelos e configurações do OpenCode Go buscando ativamente rankings, analisando custos no budget compartilhado e aplicando isolamento de skills/MCPs.
---

# OpenCode Agent Optimizer

Quando o usuário desejar atualizar a configuração do OpenCode Go, siga este fluxo autônomo para garantir a melhor estratégia de economia de budget e precisão de agentes:

## Passo 1: Busca de Modelos e Entendimento do Budget
1. Acesse `https://opencode.ai/go` (ou `https://opencode.ai/docs/go/#usage-limits`) usando a ferramenta `read_url_content` para extrair a tabela de modelos disponíveis e seus "Requests per 5 hour". Combine com `opencode models opencode-go` se precisar.
2. **CRÍTICO: Entenda como o Go funciona**. O OpenCode Go possui um **budget compartilhado de $12 a cada 5 horas** (e mensal de $60), e NÃO cotas fixas individuais. 
   - A métrica "Requests per 5 hour" mostrada no site indica quantos requests você faria se gastasse TODO o budget *apenas* naquele modelo.
   - Modelos caros (ex: Grok 4.5, Kimi K3) drenam o pool financeiro muito rápido (ex: 1 request do Grok pode custar quase 30x mais que 1 request do DeepSeek V4 Pro). Modelos baratos (ex: DeepSeek V4 Flash) consomem frações de centavos.

## Passo 2: Rankeamento de Inteligência vs. Custo
Com a lista em mãos:
1. Use `search_web` para buscar benchmarks recentes (SWE-Bench, etc.) caso não saiba a força dos modelos.
2. Classifique os modelos em categorias lógicas:
   * **Tier 1 - Fronteira Premium**: Altíssima inteligência, mas drenam muito budget (< 1.000 requests teóricos/5h).
   * **Tier 1 - Fronteira Econômica**: Altíssima inteligência (ex: DeepSeek V4 Pro, Qwen3.7-Plus) mas com custo muito acessível (> 3.000 requests teóricos/5h).
   * **Tier 2 - Força de Trabalho**: Modelos focados em altíssima velocidade e custo irrisório (> 20.000 requests teóricos/5h).

## Passo 3: Matemática de Distribuição (Proteção de Budget)
Para maximizar os $12/5h, aplique a seguinte lógica nos agentes:

1. **Oracle (O Arquiteto de Emergência)**
   - **Regra**: Escolha o modelo #1 absoluto (Fronteira Premium), não importa quão caro.
   - **Lógica de Budget**: Como o Oracle é chamado pouquíssimas vezes (geralmente só a pedido ou para debater problemas impossíveis), o alto custo por request é suportável.

2. **Orchestrator (O Cérebro do Loop)**
   - **Regra**: Escolha o modelo **Fronteira Econômica** mais forte (ex: > 3.000 requests/5h). Adicione fallbacks (ex: `fallback_models`).
   - **Lógica de Budget**: O Orchestrator roda em todas as iterações. Se você usar um modelo "Fronteira Premium" aqui, o budget de $12 vai secar em poucos minutos. A cota teórica dele no site deve ser >= 3.000 para não estourar o limite de 5h num dia normal.

3. **Workforce (Librarian, Explorer, Designer, Fixer)**
   - **Regra**: Escolha os melhores modelos **Tier 2 - Força de Trabalho**.
   - **Lógica de Budget**: Fazem o trabalho pesado (pesquisa intensiva, greps, etc). Usando modelos > 20.000 req/5h (ex: Flash, MiMo), seu budget se mantém quase intacto para o Orchestrator pensar em paz.

## Passo 4: Isolamento Curado de Skills e MCPs
Para evitar alucinações (ex: um pesquisador tentando editar código), configure as arrays `skills` e `mcps` no slim config inspirando-se em bons presets curados:
- **Orchestrator**: Mantém acesso amplo (ex: `skills: ["*"], mcps: ["*", "!context7"]`).
- **Oracle**: Foque apenas em skills consultivas de alto nível (ex: `skills: ["simplify", "web-perf"], mcps: []`).
- **Librarian**: Deve focar estritamente em extração e leitura. Remova ferramentas editoriais (ex: `skills: [], mcps: ["websearch", "context7", "grep_app"]`).
- **Designer**: Foque em habilidades de front-end (ex: `skills: ["agent-browser", "make-interfaces-feel-better", "vue"], mcps: []`).
- **Explorer / Fixer**: Foco em ambiente e testes (ex: `skills: ["vitest", "pnpm", "vite"], mcps: ["codegraph"]` ou vazio).
Adapte as escolhas propostas dependendo dos requerimentos do usuário e ferramentas locais.

## Arquivos Alvo
- `/Users/paulohernane/.config/opencode/opencode.json` (apenas para `model` e `small_model`)
- `/Users/paulohernane/.config/opencode/oh-my-opencode-slim.jsonc` (para orquestrar a array completa: `model`, `fallback_models`, `skills`, `mcps` por agente).

## Passo 5: Finalização
Reescreva os arquivos usando as ferramentas adequadas e apresente ao usuário um relatório claro sobre a estratégia adotada, focando em como o budget foi blindado e por que o isolamento de skills tornará o agente mais esperto e focado.
