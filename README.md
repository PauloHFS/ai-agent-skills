# AI Agent Skills Collection

Bem-vindo ao meu repositório de skills customizadas para vários assistentes baseados em IA! 🚀

Este monorepo contém habilidades que ajudam agentes de inteligência artificial a realizarem tarefas específicas com mais eficiência, segurança e precisão.

## 📦 Skills Disponíveis

| Nome | Descrição |
| ---- | --------- |
| [agentic-qa](./skills/agentic-qa/SKILL.md) | Skill de Agentic QA & testes E2E com emulação de personas, discovery de bugs, validação de fluxos, triagem de issues e PRs autônomos. |
| [opencode-agent-optimizer](./skills/opencode-agent-optimizer/SKILL.md) | Otimiza configurações e modelos do OpenCode Go (budget, skills, MCPs) via regras determinísticas de alocação. |

## ⚙️ Como Instalar

Você pode adicionar qualquer uma dessas skills diretamente no seu agente local usando a CLI do ecosistema.

Por exemplo, para instalar o `opencode-agent-optimizer`:

```bash
# Exemplo genérico, substitua de acordo com a ferramenta de CLI que você utiliza:
npx skills add github:PauloHFS/ai-agent-skills/skills/opencode-agent-optimizer
```

Ou, se preferir adicionar manualmente:

1. Clone o repositório:
   ```bash
   git clone https://github.com/PauloHFS/ai-agent-skills.git
   ```
2. Copie a pasta da skill desejada para a sua pasta de configurações locais (geralmente `~/.gemini/config/skills/`).

## 🤝 Como Contribuir

Sinta-se livre para abrir **Issues** relatando bugs ou sugerir melhorias nas skills através de **Pull Requests**. Toda ajuda é bem-vinda!
