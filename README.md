# cerebro-integra

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**Kit de integraêÂ§êÂ£o do segundo cêÂ©rebro.** Liga uma pasta de Markdown criada pelo [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) aos sistemas que vocêÂª jêÂ¡ tem: um bot de Telegram, um site ou app (API HTTP local), bancos e catêÂ¡logos (importadores), automaêÂ§êÂµes (n8n) e voz.

Node.js 20 ou superior. **Zero dependêÂªncias npm.** Tudo em portuguêÂªs do Brasil.

## O problema

O segundo cêÂ©rebro funciona muito bem dentro do terminal: vocêÂª abre o Claude Code ou o Codex na pasta, e o agente lêÂª `contexto/`, `wiki/`, `decisoes/` e responde com o que sabe de vocêÂª.

SêÂ³ que a vida nêÂ£o acontece no terminal. A pergunta chega pelo Telegram, no êÂ´nibus. O site da sua empresa precisa mostrar o catêÂ¡logo que estêÂ¡ na wiki. O banco de dados gera registros novos toda noite que deveriam virar notas em `fontes/`. Uma automaêÂ§êÂ£o no n8n quer consultar suas prioridades antes de decidir o que fazer. VocêÂª quer perguntar em voz alta e ouvir a resposta.

Sem uma ponte, cada uma dessas integraêÂ§êÂµes vira um script improvisado que lêÂª arquivos direto, sem controle de seguranêÂ§a e sem respeitar as convenêÂ§êÂµes do cêÂ©rebro (nomes de arquivo, frontmatter, registros). O **cerebro-integra** êÂ© essa ponte, uma vez sêÂ³, do jeito certo.

## Mapa dos adaptadores

```
                    ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                    ê¢ââ        seu segundo cêÂ©rebro            ê¢ââ
                    ê¢ââ  contexto/  wiki/  fontes/  decisoes/ ê¢ââ
                    ê¢ââ  projetos/  conexoes.md  rotinas/     ê¢ââ
                    ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                                       ê¢ââ
                            ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                            ê¢ââ   lib/cerebro.mjs   ê¢ââ  ê¢â Â nêÂºcleo: localizar, buscar,
                            ê¢ââ  (leitura segura +  ê¢ââ    ler com bloqueio de traversal,
                            ê¢ââ   escrita anexada)  ê¢ââ    gravar fonte, decisêÂ£o, execuêÂ§êÂ£o
                            ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
          ê¢ââ              ê¢ââ             ê¢ââ             ê¢ââ              ê¢ââ
   ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
   ê¢ââ api/        ê¢ââ ê¢ââ telegram/ ê¢ââ ê¢ââimportadoresê¢ââ ê¢ââ n8n/      ê¢ââ ê¢ââ voz/        ê¢ââ
   ê¢ââ servidor    ê¢ââ ê¢ââ bot       ê¢ââ ê¢ââ json, csv, ê¢ââ ê¢ââ fluxo-    ê¢ââ ê¢ââ voz.sh      ê¢ââ
   ê¢ââ HTTP JSON   ê¢ââ ê¢ââ long poll ê¢ââ ê¢ââ pasta,     ê¢ââ ê¢ââ exemplo   ê¢ââ ê¢ââ STTê¢â âAPIê¢â âTTS ê¢ââ
   ê¢ââ 127.0.0.1   ê¢ââ ê¢ââ comandos  ê¢ââ ê¢ââ exportar   ê¢ââ ê¢ââ webhook   ê¢ââ ê¢ââ por env     ê¢ââ
   ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢ââ              ê¢ââ             ê¢ââ             ê¢ââ              ê¢ââ
     site / app      Telegram     banco / CSV /     n8n / Make    microfone /
     / painel                     planilha / pasta                 caixa de som
```

| Adaptador | Arquivo | O que faz |
|---|---|---|
| API HTTP local | `api/servidor.mjs` | ExpêÂµe o cêÂ©rebro em JSON (`/buscar`, `/contexto`, `/prioridades`, `/pagina`, `/projetos`, `/conexoes`, e escrita opcional em `/decisao`, `/fonte`, `/rotina/execucao`). |
| Bot de Telegram | `telegram/bot.mjs` | `/buscar`, `/prioridades`, `/contexto`, `/decisao`, `/fonte`, `/rotina`; texto livre responde via `RESPONDER_CMD` ou busca. |
| Importar JSON | `importadores/importar-json.mjs` | CatêÂ¡logo ou registros ê¢â â uma nota por item em `fontes/`, com mapa de campos. Idempotente. |
| Importar CSV | `importadores/importar-csv.mjs` | O mesmo para planilhas, com parser prêÂ³prio (aspas, `;`, BOM, CRLF). |
| Importar pasta | `importadores/importar-pasta.mjs` | Copia `.md`/`.txt` de uma pasta externa com prefixo de data e log. |
| Exportar wiki | `importadores/exportar-wiki.mjs` | `wiki/` ê¢â â um JSON com pêÂ¡ginas, frontmatter, links e diagnêÂ³stico. |
| n8n | `n8n/fluxo-exemplo.json` | Workflow pronto: webhook ê¢â â `/buscar` ê¢â â resposta. |
| Voz | `voz/voz.sh` | STT configurêÂ¡vel ê¢â â cêÂ©rebro ê¢â â TTS configurêÂ¡vel. Modo `--texto` para testar sem êÂ¡udio. |

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## InstalaêÂ§êÂ£o em 1 minuto

```bash
git clone https://github.com/linnoff88-dev/cerebro-integra.git
cd cerebro-integra
cp .env.exemplo .env          # edite CEREBRO_DIR apontando para o seu cêÂ©rebro
npm test                      # opcional: confere que tudo funciona aqui
npm run api                   # sobe a API em http://127.0.0.1:4650
```

Sem `npm install`: nêÂ£o hêÂ¡ dependêÂªncias. Detalhes, systemd e instruêÂ§êÂµes para o agente em [INSTALAR.md](INSTALAR.md).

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
    { "caminho": "fontes/2026-08-18-reuniao-kickoff-fase-2.md", "titulo": "ReuniêÂ£o de kickoff da fase 2", "pontos": 4, "trecho": "..." }
  ]
}
```

**Telegram.** Com `TELEGRAM_TOKEN` e `TELEGRAM_CHATS` no `.env`:

```bash
npm run bot
```

No chat: `/prioridades` lista o trimestre; `/decisao Usar API local | O site consulta a API | Evita duplicar dados` registra em `decisoes/registro.md`; encaminhar qualquer mensagem grava uma nota em `fontes/`.

**Importar JSON.** CatêÂ¡logo com mapa de campos:

```bash
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 340 êÂ· pulados (jêÂ¡ existiam): 0
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 0 êÂ· pulados (jêÂ¡ existiam): 340      ê¢â Â rodar de novo nêÂ£o duplica
```

**Importar CSV.** `node importadores/importar-csv.mjs produtos.csv --config mapa.json`

**Importar pasta.** `node importadores/importar-pasta.mjs ~/Documentos/notas --prefixo notas`

**Exportar wiki.** `node importadores/exportar-wiki.mjs --saida wiki.json` gera um JSON que seu site ou sua busca consomem.

**n8n.** Importe `n8n/fluxo-exemplo.json`, defina `CEREBRO_API` e `CEREBRO_TOKEN` no ambiente do n8n, e chame o webhook com `{"q": "prioridades"}`.

**Voz.** Sem microfone, para testar a ponte:

```bash
TTS_CMD='espeak-ng -v pt-br --stdin' voz/voz.sh --texto "o que sabemos sobre o catêÂ¡logo"
```

## SeguranêÂ§a

O cêÂ©rebro tem dados pessoais. O kit êÂ© conservador por padrêÂ£o:

- **Loopback.** A API escuta sêÂ³ em `127.0.0.1`. Expor para fora exige `CEREBRO_HOST` explêÂ­cito, e mesmo assim recomenda-se um proxy com HTTPS.
- **Token.** Com `CEREBRO_TOKEN` definido, toda rota (menos `/saude`) exige `Authorization: Bearer <token>`, comparado em tempo constante.
- **Escrita opt-in.** `POST` na API e os comandos de escrita do bot sêÂ³ funcionam com `CEREBRO_ESCRITA=1`. Mesmo ligada, a escrita êÂ© sempre *anexar*: fonte existente nunca êÂ© sobrescrita, registros sêÂ³ ganham linhas.
- **Chats permitidos.** O bot sêÂ³ responde aos IDs em `TELEGRAM_CHATS`. Sem a lista, ele nêÂ£o sobe. Mensagens de outros chats sêÂ£o ignoradas em silêÂªncio.
- **Sem traversal.** `/pagina` sêÂ³ lêÂª `.md`/`.txt` dentro da raiz do cêÂ©rebro; `..`, caminhos absolutos, codificados e links simbêÂ³licos para fora sêÂ£o bloqueados.
- **Nunca segredos.** O token do Telegram êÂ© removido de qualquer mensagem de erro ou log. O `.env` estêÂ¡ no `.gitignore`. O fluxo n8n usa `$env.CEREBRO_TOKEN`, nunca um valor literal.
- **CORS desligado.** SêÂ³ com `CEREBRO_CORS=<origem>`.

Mais em [docs/seguranca.md](docs/seguranca.md).

## DocumentaêÂ§êÂ£o

- [INSTALAR.md](INSTALAR.md): clone, `.env`, API e bot como serviêÂ§o (systemd), instruêÂ§êÂµes para o agente.
- [docs/arquitetura.md](docs/arquitetura.md): como as peêÂ§as se encaixam e por quêÂª.
- [docs/api.md](docs/api.md): cada rota com requisiêÂ§êÂ£o e resposta.
- [docs/telegram.md](docs/telegram.md): BotFather, chat id, comandos, `RESPONDER_CMD`.
- [docs/importadores.md](docs/importadores.md): mapa de campos, exemplos JSON/CSV, idempotêÂªncia.
- [docs/n8n.md](docs/n8n.md), [docs/voz.md](docs/voz.md), [docs/seguranca.md](docs/seguranca.md).
- [docs/receitas.md](docs/receitas.md): trêÂªs receitas completas (bot existente, site, banco ê¢â â wiki toda noite).
- [CHANGELOG.md](CHANGELOG.md).

## Testes

```bash
npm test
```

Resultado em 2026-09-07 (Node 24.13.0, Linux):

```
ê¢âÂ¹ tests 73
ê¢âÂ¹ suites 17
ê¢âÂ¹ pass 73
ê¢âÂ¹ fail 0
```

O que cobrem: nêÂºcleo (busca sem acento, leitura com bloqueio de traversal por `..`, absoluto, codificado e symlink, fonte idempotente, decisêÂ£o no formato do kit, execuêÂ§êÂ£o de rotina inserida no topo da tabela), API (todas as rotas em porta livre, 401 sem token, 403 sem `CEREBRO_ESCRITA`, 400 em JSON invêÂ¡lido, CORS), importadores JSON e CSV (arquivos esperados numa cêÂ³pia temporêÂ¡ria da fixture, sem duplicar na segunda rodada, parser CSV com aspas/BOM/CRLF/`;`), pasta (prefixo de data, log, sem duplicar), exportar-wiki (pêÂ¡ginas, links, frontmatter, links quebrados e êÂ³rfêÂ£s), bot (parser de comandos e handler completo sem rede, cliente Telegram com `fetch` falso, ocultaêÂ§êÂ£o de token), n8n (JSON vêÂ¡lido, conexêÂµes coerentes, token sêÂ³ por env) e voz (`bash -n`, `--texto` contra a API em processo com `TTS_CMD=cat`, `RESPONDER_CMD`).

## Perguntas frequentes

**Preciso do astra-2cerebro instalado?** Precisa de uma pasta com a estrutura dele (ao menos `AGENTS.md` ou `CLAUDE.md`, `contexto/`, `fontes/`). `test/fixture/` êÂ© um cêÂ©rebro mêÂ­nimo de exemplo que vocêÂª pode copiar para experimentar.

**Funciona com Obsidian ou outra pasta de Markdown?** Funciona para busca e leitura. A escrita segue as convenêÂ§êÂµes do kit (`fontes/AAAA-MM-DD-slug.md`, `decisoes/registro.md`, `rotinas/registro.md`); se a pasta nêÂ£o as tiver, os arquivos sêÂ£o criados.

**Posso expor a API na internet?** NêÂ£o diretamente. Coloque atrêÂ¡s de um proxy com HTTPS, use `CEREBRO_TOKEN`, e pense se realmente precisa: o bot de Telegram e o n8n resolvem a maioria dos casos sem abrir porta.

**O bot responde texto livre com IA?** SêÂ³ se vocêÂª definir `RESPONDER_CMD` (por exemplo `claude -p`, rodando na pasta do cêÂ©rebro). Sem isso, texto livre devolve os resultados da busca. O kit nêÂ£o chama nenhum modelo por conta prêÂ³pria.

**E se a wiki ainda nêÂ£o existe?** `/buscar` e `/contexto` funcionam com o que houver. `exportar-wiki` avisa que falta `wiki/`.

**Como sei que uma rotina rodou?** `POST /rotina/execucao` (ou `/rotina <id> ok` no bot) anexa uma linha em `rotinas/registro.md`. êâ° a evidêÂªncia que o `/auditar` do kit procura.

**Windows?** A API, o bot e os importadores rodam em qualquer sistema com Node 20+. `voz/voz.sh` precisa de bash (WSL ou Git Bash).

## CrêÂ©ditos e licenêÂ§a

ConstruêÂ­do sobre o [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), o kit de segundo cêÂ©rebro em Markdown para Claude Code e Codex. Este projeto reaproveita a estrutura de pastas e as convenêÂ§êÂµes de arquivo do kit; nada mais.

MIT. Copyright (c) 2026 linnoff88-dev.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe