# cerebro-integra

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

**Kit de integraÃ§Ã£o do segundo cÃ©rebro.** Liga uma pasta de Markdown criada pelo [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) aos sistemas que vocÃª jÃ¡ tem: um bot de Telegram, um site ou app (API HTTP local), bancos e catÃ¡logos (importadores), automaÃ§Ãµes (n8n) e voz.

Node.js 20 ou superior. **Zero dependÃªncias npm.** Tudo em portuguÃªs do Brasil.

## O problema

O segundo cÃ©rebro funciona muito bem dentro do terminal: vocÃª abre o Claude Code ou o Codex na pasta, e o agente lÃª `contexto/`, `wiki/`, `decisoes/` e responde com o que sabe de vocÃª.

SÃ³ que a vida nÃ£o acontece no terminal. A pergunta chega pelo Telegram, no Ã´nibus. O site da sua empresa precisa mostrar o catÃ¡logo que estÃ¡ na wiki. O banco de dados gera registros novos toda noite que deveriam virar notas em `fontes/`. Uma automaÃ§Ã£o no n8n quer consultar suas prioridades antes de decidir o que fazer. VocÃª quer perguntar em voz alta e ouvir a resposta.

Sem uma ponte, cada uma dessas integraÃ§Ãµes vira um script improvisado que lÃª arquivos direto, sem controle de seguranÃ§a e sem respeitar as convenÃ§Ãµes do cÃ©rebro (nomes de arquivo, frontmatter, registros). O **cerebro-integra** Ã© essa ponte, uma vez sÃ³, do jeito certo.

## Mapa dos adaptadores

```
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                    â”‚        seu segundo cÃ©rebro            â”‚
                    â”‚  contexto/  wiki/  fontes/  decisoes/ â”‚
                    â”‚  projetos/  conexoes.md  rotinas/     â”‚
                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                       â”‚
                            â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                            â”‚   lib/cerebro.mjs   â”‚  â† nÃºcleo: localizar, buscar,
                            â”‚  (leitura segura +  â”‚    ler com bloqueio de traversal,
                            â”‚   escrita anexada)  â”‚    gravar fonte, decisÃ£o, execuÃ§Ã£o
                            â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
          â”‚              â”‚             â”‚             â”‚              â”‚
   â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”
   â”‚ api/        â”‚ â”‚ telegram/ â”‚ â”‚importadoresâ”‚ â”‚ n8n/      â”‚ â”‚ voz/        â”‚
   â”‚ servidor    â”‚ â”‚ bot       â”‚ â”‚ json, csv, â”‚ â”‚ fluxo-    â”‚ â”‚ voz.sh      â”‚
   â”‚ HTTP JSON   â”‚ â”‚ long poll â”‚ â”‚ pasta,     â”‚ â”‚ exemplo   â”‚ â”‚ STTâ†’APIâ†’TTS â”‚
   â”‚ 127.0.0.1   â”‚ â”‚ comandos  â”‚ â”‚ exportar   â”‚ â”‚ webhook   â”‚ â”‚ por env     â”‚
   â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
          â”‚              â”‚             â”‚             â”‚              â”‚
     site / app      Telegram     banco / CSV /     n8n / Make    microfone /
     / painel                     planilha / pasta                 caixa de som
```

| Adaptador | Arquivo | O que faz |
|---|---|---|
| API HTTP local | `api/servidor.mjs` | ExpÃµe o cÃ©rebro em JSON (`/buscar`, `/contexto`, `/prioridades`, `/pagina`, `/projetos`, `/conexoes`, e escrita opcional em `/decisao`, `/fonte`, `/rotina/execucao`). |
| Bot de Telegram | `telegram/bot.mjs` | `/buscar`, `/prioridades`, `/contexto`, `/decisao`, `/fonte`, `/rotina`; texto livre responde via `RESPONDER_CMD` ou busca. |
| Importar JSON | `importadores/importar-json.mjs` | CatÃ¡logo ou registros â†’ uma nota por item em `fontes/`, com mapa de campos. Idempotente. |
| Importar CSV | `importadores/importar-csv.mjs` | O mesmo para planilhas, com parser prÃ³prio (aspas, `;`, BOM, CRLF). |
| Importar pasta | `importadores/importar-pasta.mjs` | Copia `.md`/`.txt` de uma pasta externa com prefixo de data e log. |
| Exportar wiki | `importadores/exportar-wiki.mjs` | `wiki/` â†’ um JSON com pÃ¡ginas, frontmatter, links e diagnÃ³stico. |
| n8n | `n8n/fluxo-exemplo.json` | Workflow pronto: webhook â†’ `/buscar` â†’ resposta. |
| Voz | `voz/voz.sh` | STT configurÃ¡vel â†’ cÃ©rebro â†’ TTS configurÃ¡vel. Modo `--texto` para testar sem Ã¡udio. |

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## InstalaÃ§Ã£o em 1 minuto

```bash
git clone https://github.com/linnoff88-dev/cerebro-integra.git
cd cerebro-integra
cp .env.exemplo .env          # edite CEREBRO_DIR apontando para o seu cÃ©rebro
npm test                      # opcional: confere que tudo funciona aqui
npm run api                   # sobe a API em http://127.0.0.1:4650
```

Sem `npm install`: nÃ£o hÃ¡ dependÃªncias. Detalhes, systemd e instruÃ§Ãµes para o agente em [INSTALAR.md](INSTALAR.md).

## Um exemplo por adaptador

**API.** Busca em todas as notas:

```bash
curl 'http://127.0.0.1:4650/buscar?q=catalogo&limite=3'
```

```json
{
  "consulta": "catalogo",
  "total": 3,
  "resultados": [
    { "caminho": "fontes/2026-08-18-reuniao-kickoff-fase-2.md", "titulo": "ReuniÃ£o de kickoff da fase 2", "pontos": 4, "trecho": "..." }
  ]
}
```

**Telegram.** Com `TELEGRAM_TOKEN` e `TELEGRAM_CHATS` no `.env`:

```bash
npm run bot
```

No chat: `/prioridades` lista o trimestre; `/decisao Usar API local | O site consulta a API | Evita duplicar dados` registra em `decisoes/registro.md`; encaminhar qualquer mensagem grava uma nota em `fontes/`.

**Importar JSON.** CatÃ¡logo com mapa de campos:

```bash
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 340 Â· pulados (jÃ¡ existiam): 0
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 0 Â· pulados (jÃ¡ existiam): 340      â† rodar de novo nÃ£o duplica
```

**Importar CSV.** `node importadores/importar-csv.mjs produtos.csv --config mapa.json`

**Importar pasta.** `node importadores/importar-pasta.mjs ~/Documentos/notas --prefixo notas`

**Exportar wiki.** `node importadores/exportar-wiki.mjs --saida wiki.json` gera um JSON que seu site ou sua busca consomem.

**n8n.** Importe `n8n/fluxo-exemplo.json`, defina `CEREBRO_API` e `CEREBRO_TOKEN` no ambiente do n8n, e chame o webhook com `{"q": "prioridades"}`.

**Voz.** Sem microfone, para testar a ponte:

```bash
TTS_CMD='espeak-ng -v pt-br --stdin' voz/voz.sh --texto "o que sabemos sobre o catÃ¡logo"
```

## SeguranÃ§a

O cÃ©rebro tem dados pessoais. O kit Ã© conservador por padrÃ£o:

- **Loopback.** A API escuta sÃ³ em `127.0.0.1`. Expor para fora exige `CEREBRO_HOST` explÃ­cito, e mesmo assim recomenda-se um proxy com HTTPS.
- **Token.** Com `CEREBRO_TOKEN` definido, toda rota (menos `/saude`) exige `Authorization: Bearer <token>`, comparado em tempo constante.
- **Escrita opt-in.** `POST` na API e os comandos de escrita do bot sÃ³ funcionam com `CEREBRO_ESCRITA=1`. Mesmo ligada, a escrita Ã© sempre *anexar*: fonte existente nunca Ã© sobrescrita, registros sÃ³ ganham linhas.
- **Chats permitidos.** O bot sÃ³ responde aos IDs em `TELEGRAM_CHATS`. Sem a lista, ele nÃ£o sobe. Mensagens de outros chats sÃ£o ignoradas em silÃªncio.
- **Sem traversal.** `/pagina` sÃ³ lÃª `.md`/`.txt` dentro da raiz do cÃ©rebro; `..`, caminhos absolutos, codificados e links simbÃ³licos para fora sÃ£o bloqueados.
- **Nunca segredos.** O token do Telegram Ã© removido de qualquer mensagem de erro ou log. O `.env` estÃ¡ no `.gitignore`. O fluxo n8n usa `$env.CEREBRO_TOKEN`, nunca um valor literal.
- **CORS desligado.** SÃ³ com `CEREBRO_CORS=<origem>`.

Mais em [docs/seguranca.md](docs/seguranca.md).

## DocumentaÃ§Ã£o

- [INSTALAR.md](INSTALAR.md): clone, `.env`, API e bot como serviÃ§o (systemd), instruÃ§Ãµes para o agente.
- [docs/arquitetura.md](docs/arquitetura.md): como as peÃ§as se encaixam e por quÃª.
- [docs/api.md](docs/api.md): cada rota com requisiÃ§Ã£o e resposta.
- [docs/telegram.md](docs/telegram.md): BotFather, chat id, comandos, `RESPONDER_CMD`.
- [docs/importadores.md](docs/importadores.md): mapa de campos, exemplos JSON/CSV, idempotÃªncia.
- [docs/n8n.md](docs/n8n.md), [docs/voz.md](docs/voz.md), [docs/seguranca.md](docs/seguranca.md).
- [docs/receitas.md](docs/receitas.md): trÃªs receitas completas (bot existente, site, banco â†’ wiki toda noite).
- [CHANGELOG.md](CHANGELOG.md).

## Testes

```bash
npm test
```

Resultado em 2026-09-07 (Node 24.13.0, Linux):

```
â„¹ tests 73
â„¹ suites 17
â„¹ pass 73
â„¹ fail 0
```

O que cobrem: nÃºcleo (busca sem acento, leitura com bloqueio de traversal por `..`, absoluto, codificado e symlink, fonte idempotente, decisÃ£o no formato do kit, execuÃ§Ã£o de rotina inserida no topo da tabela), API (todas as rotas em porta livre, 401 sem token, 403 sem `CEREBRO_ESCRITA`, 400 em JSON invÃ¡lido, CORS), importadores JSON e CSV (arquivos esperados numa cÃ³pia temporÃ¡ria da fixture, sem duplicar na segunda rodada, parser CSV com aspas/BOM/CRLF/`;`), pasta (prefixo de data, log, sem duplicar), exportar-wiki (pÃ¡ginas, links, frontmatter, links quebrados e Ã³rfÃ£s), bot (parser de comandos e handler completo sem rede, cliente Telegram com `fetch` falso, ocultaÃ§Ã£o de token), n8n (JSON vÃ¡lido, conexÃµes coerentes, token sÃ³ por env) e voz (`bash -n`, `--texto` contra a API em processo com `TTS_CMD=cat`, `RESPONDER_CMD`).

## Perguntas frequentes

**Preciso do astra-2cerebro instalado?** Precisa de uma pasta com a estrutura dele (ao menos `AGENTS.md` ou `CLAUDE.md`, `contexto/`, `fontes/`). `test/fixture/` Ã© um cÃ©rebro mÃ­nimo de exemplo que vocÃª pode copiar para experimentar.

**Funciona com Obsidian ou outra pasta de Markdown?** Funciona para busca e leitura. A escrita segue as convenÃ§Ãµes do kit (`fontes/AAAA-MM-DD-slug.md`, `decisoes/registro.md`, `rotinas/registro.md`); se a pasta nÃ£o as tiver, os arquivos sÃ£o criados.

**Posso expor a API na internet?** NÃ£o diretamente. Coloque atrÃ¡s de um proxy com HTTPS, use `CEREBRO_TOKEN`, e pense se realmente precisa: o bot de Telegram e o n8n resolvem a maioria dos casos sem abrir porta.

**O bot responde texto livre com IA?** SÃ³ se vocÃª definir `RESPONDER_CMD` (por exemplo `claude -p`, rodando na pasta do cÃ©rebro). Sem isso, texto livre devolve os resultados da busca. O kit nÃ£o chama nenhum modelo por conta prÃ³pria.

**E se a wiki ainda nÃ£o existe?** `/buscar` e `/contexto` funcionam com o que houver. `exportar-wiki` avisa que falta `wiki/`.

**Como sei que uma rotina rodou?** `POST /rotina/execucao` (ou `/rotina <id> ok` no bot) anexa uma linha em `rotinas/registro.md`. Ã‰ a evidÃªncia que o `/auditar` do kit procura.

**Windows?** A API, o bot e os importadores rodam em qualquer sistema com Node 20+. `voz/voz.sh` precisa de bash (WSL ou Git Bash).

## CrÃ©ditos e licenÃ§a

ConstruÃ­do sobre o [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), o kit de segundo cÃ©rebro em Markdown para Claude Code e Codex. Este projeto reaproveita a estrutura de pastas e as convenÃ§Ãµes de arquivo do kit; nada mais.

MIT. Copyright (c) 2026 linnoff88-dev.

---

Projeto adaptado da comunidade ARCKHÉ TDS - Marca Arckhe