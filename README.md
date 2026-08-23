# AI Agent Skills Collection

Bem-vindo ao meu repositório de skills customizadas para vários assistentes baseados em IA! 🚀

Este monorepo contém habilidades que ajudam agentes de inteligência artificial a realizarem tarefas específicas com mais eficiência, segurança e precisão.

## 📦 Skills Disponíveis

| Nome | Descrição | Comando de Instalação |
| ---- | --------- | --------------------- |
| [agentic-qa](./skills/agentic-qa/SKILL.md) | Suíte autônoma de QA & testes E2E com emulação de personas, discovery de bugs, triagem de issues e correções paralelas. | `npx skills add github:PauloHFS/ai-agent-skills/skills/agentic-qa` |
| [opencode-agent-optimizer](./skills/opencode-agent-optimizer/SKILL.md) | Otimiza configurações e modelos do OpenCode Go (budget, skills, MCPs) via regras determinísticas de alocação. | `npx skills add github:PauloHFS/ai-agent-skills/skills/opencode-agent-optimizer` |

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
