# ChatBarSide for OpenCode

**A barra lateral do OpenCode para VS Code, Cursor, Windsurf, VSCodium e Antigravity — sempre ao seu lado.**

Converse com o OpenCode dentro da barra lateral do editor, envie código selecionado com um clique e mantenha o tema do editor. O ChatBarSide é BYOK (traga sua própria chave): suas sessões, modelos, provedores e histórico ficam no OpenCode — o ChatBarSide não adiciona créditos de IA próprios.

> **Acesso antecipado:** Esta extensão está em acesso antecipado. Os recursos PRO serão lançados junto com contas/assinaturas (licenciamento via Dodo Payments planejado; preços a decidir). Até lá, o limite diário gratuito é aplicado localmente e é configurável na opção `chatbarside.freeDailyLimit` (padrão: 50 mensagens/dia, `0` = ilimitado).

## Capturas de tela

| Tela inicial de instalação — o ChatBarSide detecta a ausência do CLI do OpenCode e mostra o comando certo | Chat nativo (bolhas estilo WhatsApp, seletores de modelo e agente) |
|---|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/gate.png" width="420" alt="Tela inicial do ChatBarSide: CLI do OpenCode não instalado, comando de instalação com botão de copiar, abrir terminal e verificar novamente"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/chat.png" width="420" alt="Chat nativo do ChatBarSide na barra lateral do VS Code, com lista de conversas, respostas com código e composer"> |

| Conectado — agora escolha a pasta de trabalho (passo 2 da primeira instalação) |
|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/choose-folder.png" width="420" alt="ChatBarSide conectado ao OpenCode, pedindo para abrir a pasta do projeto para registrar as novas conversas nela"> |

| Painel de conexão — URL do serviço, modo, workspace, versão do CLI, provedores | Tela de logs de diagnóstico | Paleta de comandos slash |
|---|---|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/connection.png" width="300" alt="Painel de conexão do ChatBarSide com status do serviço, workspace e provedores"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/logs.png" width="300" alt="Tela de logs embutida do ChatBarSide com filtro, copiar, baixar e limpar"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/slash-commands.png" width="300" alt="Paleta de comandos slash do ChatBarSide no composer, por exemplo /redo e /review"> |

## Recursos

- Chat nativo do OpenCode na barra lateral: respostas em streaming, raciocínio e ferramentas, cartões de aprovação de permissão, anexos (imagens/arquivos), enviar com Enter cria conversa nova
- **Primeira instalação guiada**: detecta a ausência do CLI do OpenCode e recomenda o comando certo, conecta no serviço em segundo plano automaticamente e só então pede para escolher a pasta de trabalho
- **Login de 1 clique**: o ChatBarSide autentica automaticamente na primeira conexão — sem tela de pareamento
- Enviar seleção de código com um clique (Ctrl+Alt+S); seletor completo de modelos com busca, favoritos e provedores; seletor de agentes (Build/Plan/agentes customizados) e modos de agente editáveis (Ask, Code, Debug, Plan, Orchestrator)
- Paleta de comandos slash (`/`) e menções `@file` — digite `@` para anexar um arquivo do workspace sem sair do teclado; rascunhos por conversa, fixar/arquivar/renomear/etiquetas, busca em todas as conversas, exportação Markdown/JSON, fork e revert de mensagens
- Integração com o tema do editor (auto/escuro/claro) e interface em EN + PT-BR
- Reiniciar servidor / abrir no navegador, tela de logs de diagnóstico embutida, painel de conexão com diagnóstico copiável

Recursos PRO (contexto avançado, histórico ilimitado, diff, exportação HTML/PDF, templates ilimitados) **ainda não estão disponíveis** — estão no roadmap.

## Instalação

- VS Code: via Marketplace (quando publicado)
- Cursor / Windsurf / Antigravity / VSCodium: via Open VSX
- VSIX manual: `code --install-extension chatbarside-for-opencode-x.x.x.vsix`

## Requisitos

- Um editor **desktop** (VS Code ^1.85.0, Cursor, Windsurf, Antigravity, VSCodium...). VS Code Web (github.dev / vscode.dev) não é suportado — o CLI do OpenCode não roda no navegador
- OpenCode CLI v2 instalado e no PATH (`opencode`); instalações v1 usam fallback standalone
- Uma pasta de trabalho aberta para registrar as novas conversas no projeto (o modo serviço conecta sem pasta — o ChatBarSide pede para abrir uma logo após conectar)

## Início rápido

1. Instale o OpenCode (`npm install -g @opencode/cli`, o pacote v2 atual — o pacote npm legado `opencode-ai` ainda é v1) e faça login nos provedores de modelo uma vez: `opencode auth login`.
2. Instale o ChatBarSide for OpenCode e clique no ícone na barra de atividades.
3. O painel conecta, autentica e abre seu chat do OpenCode automaticamente — é só mandar a mensagem.

## Free vs PRO

| | Free | PRO (em breve) |
|---|---|---|
| OpenCode na barra lateral | ✓ | ✓ |
| Enviar seleção | ✓ | ✓ |
| Tema do editor | ✓ | ✓ |
| Mensagens/dia | 50 (quando contas forem lançadas) | Ilimitado |
| Histórico local | 7 dias | Ilimitado |
| Exportação | Markdown | HTML/PDF |
| Contexto avançado | — | ✓ |
| Templates ilimitados | — | ✓ |
| Diff | — | ✓ |

## Privacidade

O ChatBarSide não coleta código-fonte, prompts ou respostas. Apenas dados operacionais futuros (e-mail, assinatura, contadores). O uso de IA é BYOK (traga sua própria chave). Pagamentos via Dodo Payments (planejado, junto com contas/assinaturas).

## Idiomas

Interface padrão em inglês; PT-BR alternável. O idioma do chat depende do OpenCode/modelo.

## FAQ

**Como usar o OpenCode na barra lateral do VS Code?** Instale o ChatBarSide, abra o ícone na barra de atividades e converse no painel OpenCode Web embutido.

**O ChatBarSide inclui créditos de IA?** Não. O ChatBarSide é BYOK — o uso de IA é fornecido pelo seu provedor OpenCode/modelo.

**O que o plano Free inclui?** OpenCode na barra lateral, envio de seleção, tema do editor, 50 mensagens/dia (quando contas forem lançadas), histórico local de 7 dias, exportação Markdown.

**Quais editores são suportados?** VS Code, Cursor, Windsurf, Antigravity e VSCodium — qualquer editor desktop compatível com VS Code (instale via Marketplace/Open VSX ou manualmente pelo VSIX).

**O ChatBarSide coleta meu código ou prompts?** Não.

**Posso usar em português?** Sim.

## Suporte e links

- Issues: https://github.com/DevEMFranco/chatbarside-for-opencode/issues
- Discussions: https://github.com/DevEMFranco/chatbarside-for-opencode/discussions
- Documentos legais: pasta `docs/` no repositório

## Aviso

O ChatBarSide é um projeto independente. Não tem afiliação, endosso ou manutenção pela equipe do OpenCode. OpenCode e o logotipo do OpenCode são marcas da Anomaly.

---

Versão em inglês: [`README.md`](README.md).
