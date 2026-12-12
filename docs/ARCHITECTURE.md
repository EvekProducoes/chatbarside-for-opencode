# ChatBarSide — Arquitetura

> v0.6.0. Este documento descreve a arquitetura atual e o plano de evolução
> para múltiplos ambientes. Nada aqui declara compatibilidade não implementada
> nem não testada.

## 1. Princípio fundamental

O ChatBarSide é uma **camada de interface** para o OpenCode, não um motor de IA.
Toda geração, ferramentas, agentes e modelos pertencem ao OpenCode, acessados
exclusivamente pela API HTTP oficial (`/api/...`, porta do Service Mode,
Basic auth server-side). O ChatBarSide não inventa endpoints e não duplica
funcionalidades do motor.

## 2. Camadas atuais

```
┌─────────────────────────────────────────────────────────┐
│ IDE Adapter (src/extension.ts, src/sidebarProvider.ts)  │  VS Code / Antigravity
│  - registro de comandos, webview, storage local, seleção│
├─────────────────────────────────────────────────────────┤
│ ChatBarSide UI (src/webview/chatApp.ts, markdown.ts,        │  Webview (TypeScript → IIFE)
│  highlight.ts)                                          │  Renderização, menus, temas
├─────────────────────────────────────────────────────────┤
│ Protocolo tipado (src/protocol.ts)                      │  Contrato host ↔ webview
├─────────────────────────────────────────────────────────┤
│ ChatBarSide Core (src/chatController.ts, eventStream.ts,    │  Regras de negócio, SSE,
│  serverManager.ts)                                      │  ciclo de vida do serviço
├─────────────────────────────────────────────────────────┤
│ OpenCode Adapter (src/opencodeApi.ts)                   │  Único ponto de contato
│                                                         │  com a API do motor
├─────────────────────────────────────────────────────────┤
│ Config / i18n (src/i18n.ts, src/i18nHelper.ts,          │  Settings, idiomas
│  shared/i18n/*.json)                                    │
└─────────────────────────────────────────────────────────┘
```

### Responsabilidades

| Camada | Arquivo(s) | Responsabilidade |
|---|---|---|
| IDE Adapter | `extension.ts`, `sidebarProvider.ts` | Ciclo de vida da extensão, webview, persistência local (organização: tags, conversas), dialogs, comandos |
| ChatBarSide UI | `webview/chatApp.ts` | Chat, mensagens, sidebar, menus, permissões (UI), temas, busca (client) |
| Protocolo | `protocol.ts` | Mensagens tipadas host↔webview (única fonte de verdade) |
| Core | `chatController.ts`, `eventStream.ts` | Estado do chat, paginação, streaming SSE, reconexão, permissões (fluxo) |
| Infra | `serverManager.ts` | Detecção do CLI, Service Mode/Standalone, diagnóstico |
| OpenCode Adapter | `opencodeApi.ts` | Chamadas HTTP autenticadas; nenhum outro módulo fala com o motor |
| Config | `i18n.ts`, `i18nHelper.ts` | Idioma (en/pt-br), traduções |

## 3. Persistência

- **Dados do motor** (sessões, mensagens, modelos): pertencem ao OpenCode.
  O ChatBarSide nunca escreve neles diretamente; usa apenas endpoints oficiais.
- **Dados próprios do ChatBarSide** (tags de conversas, chaves `chatbarside.org.v1`):
  armazenados em `workspaceState`/`globalState` com chave versionada.
  Podem ser descartados sem afetar o histórico.

## 4. Segurança

- Senha do serviço lida de `~/.local/state/opencode/service.json` e usada
  **apenas** server-side (no processo host); nunca exposta ao webview em URLs
  ou mensagens além do necessário para diagnóstico.
- CSP com nonce; sem `onclick` inline; protocolo tipado entre host e webview.
- Markdown renderizado com escape de HTML e sanitização de atributos
  (`webview/markdown.ts`).
- Anexos: apenas `file:` scheme, limite de 20 MB.
- Operações destrutivas sempre passam por confirmação no host.

## 5. Roadmap multi-IDE (não implementado ainda)

O acoplamento atual com o VS Code está isolado em duas bordas:

1. `vscode` API (extension.ts, sidebarProvider.ts, serverManager.ts).
2. Webview (roda em qualquer host que suporte webviews VS Code-compatible).

Plano de extração, em ordem de dependência:

1. **ChatBarSide Core** → pacote sem dependência de IDE (já quase puro:
   chatController/eventStream/opencodeApi não importam `vscode`).
2. **OpenCode Adapter** → pacote standalone (idem).
3. **IDE Adapters** → um pacote por ambiente (`chatbarside-vscode`,
   `chatbarside-jetbrains`, `chatbarside-cli`, …), cada um implementando a mesma
   interface de host (storage, dialogs, seleção de editor, webview ou UI nativa).
4. **ChatBarSide UI** → migrar de webview VS Code para alvo neutro quando houver
   mais de um adapter concreto consumindo-a.

**Regra**: compatibilidade só é declarada por ambiente após implementação,
empacotamento e testes reais naquele ambiente (VSIX não instala em JetBrains,
Zed, Neovim etc.).

## 6. Limitações conhecidas (v0.6.0)

- Sem endpoint oficial do OpenCode para excluir mensagem individual;
  "Excluir interação" usa o mecanismo oficial de revert/undo disponível.
- Limpar histórico recria a sessão (estratégia documentada), não é exclusão
  in-place de mensagens.
- Busca global limitada a 100 resultados por consulta (limite visível na UI).
- Modo embedded (iframe) mantido apenas como rollback via setting `chatMode`.
