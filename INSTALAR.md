ï»¿# Instalar o cerebro-integra

## Requisitos

- Node.js 20 ou superior (`node --version`).
- Um cêÂ©rebro criado pelo [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), ou qualquer pasta com `AGENTS.md`/`CLAUDE.md`, `contexto/` e `fontes/`.
- Para o bot: um token do BotFather e o ID do seu chat ([docs/telegram.md](docs/telegram.md)).
- Para a voz: bash, `curl` (ou sêÂ³ Node) e os comandos de STT/TTS que vocêÂª escolher.

Nenhum `npm install`: o kit nêÂ£o tem dependêÂªncias.

## 1. Clonar

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-integra.git
cd cerebro-integra
```

Se preferir, copie a pasta para dentro do prêÂ³prio cêÂ©rebro (por exemplo `meu-cerebro/apps/cerebro-integra`). Os scripts localizam o cêÂ©rebro subindo a partir da pasta atual quando `CEREBRO_DIR` nêÂ£o estêÂ¡ definido.

## 2. Configurar o `.env`

```bash
cp .env.exemplo .env
```

Edite pelo menos:

```
CEREBRO_DIR=/caminho/para/meu-cerebro
```

Todos os scripts leem o `.env` **da pasta atual** ao iniciar, sem sobrescrever variêÂ¡veis que jêÂ¡ existem no ambiente. Alternativa sem arquivo: `node --env-file=.env api/servidor.mjs`.

VariêÂ¡veis principais:

| VariêÂ¡vel | Usada por | PadrêÂ£o | Significado |
|---|---|---|---|
| `CEREBRO_DIR` | todos | pasta atual | raiz do cêÂ©rebro |
| `CEREBRO_PORTA` | API | `4650` | porta da API |
| `CEREBRO_HOST` | API | `127.0.0.1` | sêÂ³ mude se souber o que faz |
| `CEREBRO_TOKEN` | API, voz | vazio | exige `Authorization: Bearer` |
| `CEREBRO_ESCRITA` | API, bot | `0` | `1` liga POST e comandos de escrita |
| `CEREBRO_CORS` | API | vazio | origem permitida (ou `*`) |
| `TELEGRAM_TOKEN` | bot | | token do BotFather |
| `TELEGRAM_CHATS` | bot | | IDs permitidos, separados por vêÂ­rgula |
| `RESPONDER_CMD` | bot, voz | vazio | comando que responde texto livre |
| `STT_CMD`, `TTS_CMD`, `GRAVAR_CMD`, `CEREBRO_API` | voz | | ver [docs/voz.md](docs/voz.md) |

Gere um token forte: `openssl rand -hex 24`.

## 3. Conferir

```bash
npm test
```

Se tudo passar, o ambiente estêÂ¡ pronto. Os testes usam uma cêÂ³pia de `test/fixture/` e nunca tocam no seu cêÂ©rebro.

## 4. Subir a API

```bash
npm run api
# [api] cêÂ©rebro: /caminho/para/meu-cerebro
# [api] escutando em http://127.0.0.1:4650
# [api] token: exigido êÂ· escrita: desligada êÂ· cors: desligado
```

Teste: `curl http://127.0.0.1:4650/saude`.

Com escrita: `CEREBRO_ESCRITA=1 npm run api`.

## 5. Subir o bot

```bash
npm run bot
# [bot] @seu_bot êÂ· cêÂ©rebro: /caminho/para/meu-cerebro
# [bot] chats permitidos: 1 êÂ· escrita: desligada êÂ· responder: busca
```

Mande `/start` no chat. Se nada acontecer, confira se o ID do chat estêÂ¡ em `TELEGRAM_CHATS`.

## 6. Como serviêÂ§o (systemd, Linux)

Um serviêÂ§o por processo. Substitua `usuario` e os caminhos.

`~/.config/systemd/user/cerebro-api.service`:

```ini
[Unit]
Description=cerebro-integra API
After=network.target

[Service]
WorkingDirectory=/home/usuario/cerebro-integra
EnvironmentFile=/home/usuario/arckhe-cerebro-integra/.env
ExecStart=/usr/bin/node api/servidor.mjs
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

`~/.config/systemd/user/cerebro-bot.service`:

```ini
[Unit]
Description=cerebro-integra bot de Telegram
After=network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/home/usuario/cerebro-integra
EnvironmentFile=/home/usuario/arckhe-cerebro-integra/.env
ExecStart=/usr/bin/node telegram/bot.mjs
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

Ativar:

```bash
systemctl --user daemon-reload
systemctl --user enable --now cerebro-api cerebro-bot
systemctl --user status cerebro-api
journalctl --user -u cerebro-bot -f
loginctl enable-linger $USER     # para os serviêÂ§os subirem sem sessêÂ£o aberta
```

O `EnvironmentFile` aceita o mesmo formato do `.env` (sem `export`, sem aspas obrigatêÂ³rias).

## 7. ImportaêÂ§êÂµes agendadas (cron)

```cron
# toda noite êÂ s 23h: catêÂ¡logo ê¢â â fontes/, e registra a execuêÂ§êÂ£o na rotina
0 23 * * * cd /home/usuario/cerebro-integra && node importadores/importar-json.mjs /dados/catalogo.json --config mapas/catalogo.json >> /home/usuario/logs/importar.log 2>&1
```

A receita completa com registro em `rotinas/registro.md` estêÂ¡ em [docs/receitas.md](docs/receitas.md).

## Atualizar

```bash
git pull
npm test
systemctl --user restart cerebro-api cerebro-bot
```

## Desinstalar

Pare os serviêÂ§os, remova a pasta. O cêÂ©rebro nêÂ£o êÂ© alterado pela instalaêÂ§êÂ£o: o kit sêÂ³ grava em `fontes/`, `decisoes/registro.md` e `rotinas/registro.md`, e sêÂ³ quando vocêÂª pede.

---

## InstruêÂ§êÂµes para o agente

Se vocêÂª êÂ© um agente (Claude Code, Codex ou similar) instalando este kit para o usuêÂ¡rio, siga esta sequêÂªncia sem pular etapas. NêÂ£o peêÂ§a confirmaêÂ§êÂ£o para o que jêÂ¡ estêÂ¡ decidido aqui.

1. **Localize o cêÂ©rebro.** Procure uma pasta com `AGENTS.md` ou `CLAUDE.md` e a seêÂ§êÂ£o `## Mapa de rotas`. Se nêÂ£o existir, pare e diga ao usuêÂ¡rio que precisa instalar o astra-2cerebro primeiro (https://github.com/linnoff88-dev/astra-2cerebro). NêÂ£o crie um cêÂ©rebro por conta prêÂ³pria.
2. **Confira o Node.** `node --version` deve ser 20 ou superior. Se nêÂ£o for, informe e pare.
3. **Clone** em uma pasta irmêÂ£ do cêÂ©rebro (ou em `apps/cerebro-integra` dentro dele): `git clone https://github.com/linnoff88-dev/arckhe-cerebro-integra.git`.
4. **Crie o `.env`** a partir de `.env.exemplo`. Preencha `CEREBRO_DIR` com o caminho absoluto do cêÂ©rebro. Gere `CEREBRO_TOKEN` com `openssl rand -hex 24`. Deixe `CEREBRO_ESCRITA=0` atêÂ© o usuêÂ¡rio pedir escrita. Nunca imprima o conteêÂºdo do `.env` na conversa.
5. **Rode `npm test`** e confirme `fail 0`. Se falhar, mostre sêÂ³ as linhas de erro, nêÂ£o o log inteiro.
6. **Suba a API** em segundo plano (`npm run api`) e confirme `GET /saude` respondendo `{"ok": true}`.
7. **Registre a conexêÂ£o no cêÂ©rebro.** Adicione uma linha em `conexoes.md` na tabela de sistemas, domêÂ­nio "Conhecimento / arquivos" ou "ComunicaêÂ§êÂ£o", ferramenta `cerebro-integra (API local)`, mecanismo `script`, autenticaêÂ§êÂ£o `token no .env`, e a data de hoje em "êÅ¡ltima leitura OK". Crie `referencias/cerebro-integra-api.md` com as rotas (copie a tabela de `docs/api.md`) e o comando para subir. Use o `/vincular` do kit se estiver disponêÂ­vel para adicionar a rota no manual.
8. **SêÂ³ se o usuêÂ¡rio pedir o bot:** peêÂ§a o token do BotFather e o ID do chat (explique como obter conforme `docs/telegram.md`), preencha `TELEGRAM_TOKEN` e `TELEGRAM_CHATS`, suba com `npm run bot` e peêÂ§a ao usuêÂ¡rio para mandar `/start`.
9. **SêÂ³ se o usuêÂ¡rio pedir importaêÂ§êÂ£o:** escreva o mapa de campos em um arquivo `mapas/<nome>.json` (formato em `docs/importadores.md`), rode com `--simular` primeiro, mostre a lista de arquivos que seriam criados, e sêÂ³ entêÂ£o rode de verdade. Depois, se for recorrente, crie a rotina com o `/rotina` do kit e agende o cron com `POST /rotina/execucao` ao final (receita 3 em `docs/receitas.md`).
10. **Relate** em trêÂªs linhas: onde estêÂ¡ o kit, o que estêÂ¡ rodando (API, bot), e o que ficou registrado no cêÂ©rebro. NêÂ£o repita a documentaêÂ§êÂ£o.

Regras inviolêÂ¡veis: nêÂ£o edite arquivos do cêÂ©rebro fora de `conexoes.md`, `referencias/` e do manual (rota); nêÂ£o ligue `CEREBRO_ESCRITA=1` nem `CEREBRO_HOST` sem pedido explêÂ­cito; nêÂ£o versione `.env`; nêÂ£o exponha tokens em logs, commits ou mensagens.
