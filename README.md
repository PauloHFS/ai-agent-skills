# AI Agent Skills Collection

Bem-vindo ao meu repositório de skills customizadas para vários assistentes baseados em IA! 🚀

Este monorepo contém habilidades que ajudam agentes de inteligência artificial a realizarem tarefas específicas com mais eficiência, segurança e precisão.

## 📦 Skills Disponíveis

| Nome | Descrição | Comando de Instalação |
| ---- | --------- | --------------------- |
| [agentic-qa](./skills/agentic-qa/SKILL.md) | Suíte autônoma de QA & testes E2E com emulação de personas, discovery de bugs, triagem de issues e correções paralelas. | `npx skills add github:PauloHFS/ai-agent-skills/skills/agentic-qa` |
| [security](./skills/security-router/SKILL.md) | **Router de segurança** — ponto de entrada único para escolher entre 6 skills especializadas (API, arquitetura, frontend, backend, LLM runtime, LLM assessment). | `npx skills add github:PauloHFS/ai-agent-skills/skills/security` |
| [api-security](./skills/api-security/SKILL.md) | Checklist de segurança de API. Use ao criar, modificar ou revisar endpoints, rotas REST, controllers, middlewares de autenticação ou qualquer código que expõe uma API. | `npx skills add github:PauloHFS/ai-agent-skills/skills/api-security` |
| [architecture-security](./skills/architecture-security/SKILL.md) | Checklist de segurança de arquitetura. Use ao desenhar, discutir ou revisar arquitetura de sistemas, infraestrutura, cloud, pipelines CI/CD, diagramas de fluxo ou decisões arquiteturais. | `npx skills add github:PauloHFS/ai-agent-skills/skills/architecture-security` |
| [frontend-security](./skills/frontend-security/SKILL.md) | Checklist de segurança frontend e UI/UX. Use ao criar ou modificar componentes de interface, formulários, páginas web, aplicações SPA, CSS, HTML ou qualquer código frontend. | `npx skills add github:PauloHFS/ai-agent-skills/skills/frontend-security` |
| [llm-guardrails](./skills/llm-guardrails/SKILL.md) | Implementa guardrails de segurança para IA generativa e pipelines LLM/RAG (validação de input, PII scanning, rate limiting, circuit breaker, LGPD compliance). Use ao proteger ou corrigir gaps de segurança de IAs integradas em pipelines com plugins e RAG. | `npx skills add github:PauloHFS/ai-agent-skills/skills/llm-guardrails` |
| [llm-security-assessment](./skills/llm-security-assessment/SKILL.md) | Avalia segurança em contextos de IA generativa (RAG/LLMs) contra vulnerabilidades de OWASP LLM 2025, prioriza ações, e retorna matriz de risco e gaps. | `npx skills add github:PauloHFS/ai-agent-skills/skills/llm-security-assessment` |
| [opencode-agent-optimizer](./skills/opencode-agent-optimizer/SKILL.md) | Otimiza configurações e modelos do OpenCode Go (budget, skills, MCPs) via regras determinísticas de alocação. | `npx skills add github:PauloHFS/ai-agent-skills/skills/opencode-agent-optimizer` |
| [prelaunch-frontend](./skills/prelaunch-frontend/SKILL.md) | Checklist técnico de pré-lançamento para Frontend (layout, SEO, performance, acessibilidade, resiliência, formulários). | `npx skills add github:PauloHFS/ai-agent-skills/skills/prelaunch-frontend` |
| [prelaunch-backend](./skills/prelaunch-backend/SKILL.md) | Checklist técnico de pré-lançamento para Backend (segurança, rede, rate limiting, DB, infraestrutura, observabilidade, backups). | `npx skills add github:PauloHFS/ai-agent-skills/skills/prelaunch-backend` |
| [prelaunch-mobile](./skills/prelaunch-mobile/SKILL.md) | Checklist técnico de pré-lançamento para Mobile iOS/Android (assinatura, permissões, deep linking, push, crash reporting, lojas). | `npx skills add github:PauloHFS/ai-agent-skills/skills/prelaunch-mobile` |
| [prelaunch-ml-genai](./skills/prelaunch-ml-genai/SKILL.md) | Checklist técnico de pré-lançamento para ML/GenAI/Agentes (qualidade dados, RAG, tool calling, segurança IA, LLMOps, monitoramento). | `npx skills add github:PauloHFS/ai-agent-skills/skills/prelaunch-ml-genai` |
| [secure-coding](./skills/secure-coding/SKILL.md) | Regras de codificação segura para qualquer código de aplicação. Use ao escrever, modificar ou revisar código backend. Cobre validação de entrada, proteção contra injeção, criptografia, headers, cookies, logging e dependências. | `npx skills add github:PauloHFS/ai-agent-skills/skills/secure-coding` |

## ⚙️ Como Instalar

Você pode copiar e executar o comando de instalação diretamente da tabela acima utilizando a CLI do ecossistema:

```bash
npx skills add github:PauloHFS/ai-agent-skills/skills/<nome-da-skill>
```

Ou, se preferir adicionar manualmente:

1. Clone o repositório:
   ```bash
   git clone https://github.com/PauloHFS/ai-agent-skills.git
   ```
2. Copie a pasta da skill desejada para a sua pasta de configurações locais (geralmente `~/.gemini/config/skills/`).

## 🤝 Como Contribuir

Sinta-se livre para abrir **Issues** relatando bugs ou sugerir melhorias nas skills através de **Pull Requests**. Toda ajuda é bem-vinda!
