# Instalar o cerebro-integra

## Requisitos

- Node.js 20 ou superior (`node --version`).
- Um cÃ©rebro criado pelo [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), ou qualquer pasta com `AGENTS.md`/`CLAUDE.md`, `contexto/` e `fontes/`.
- Para o bot: um token do BotFather e o ID do seu chat ([docs/telegram.md](docs/telegram.md)).
- Para a voz: bash, `curl` (ou sÃ³ Node) e os comandos de STT/TTS que vocÃª escolher.

Nenhum `npm install`: o kit nÃ£o tem dependÃªncias.

## 1. Clonar

```bash
git clone https://github.com/linnoff88-dev/cerebro-integra.git
cd cerebro-integra
```

Se preferir, copie a pasta para dentro do prÃ³prio cÃ©rebro (por exemplo `meu-cerebro/apps/cerebro-integra`). Os scripts localizam o cÃ©rebro subindo a partir da pasta atual quando `CEREBRO_DIR` nÃ£o estÃ¡ definido.

## 2. Configurar o `.env`

```bash
cp .env.exemplo .env
```

Edite pelo menos:

```
CEREBRO_DIR=/caminho/para/meu-cerebro
```

Todos os scripts leem o `.env` **da pasta atual** ao iniciar, sem sobrescrever variÃ¡veis que jÃ¡ existem no ambiente. Alternativa sem arquivo: `node --env-file=.env api/servidor.mjs`.

VariÃ¡veis principais:

| VariÃ¡vel | Usada por | PadrÃ£o | Significado |
|---|---|---|---|
| `CEREBRO_DIR` | todos | pasta atual | raiz do cÃ©rebro |
| `CEREBRO_PORTA` | API | `4650` | porta da API |
| `CEREBRO_HOST` | API | `127.0.0.1` | sÃ³ mude se souber o que faz |
| `CEREBRO_TOKEN` | API, voz | vazio | exige `Authorization: Bearer` |
| `CEREBRO_ESCRITA` | API, bot | `0` | `1` liga POST e comandos de escrita |
| `CEREBRO_CORS` | API | vazio | origem permitida (ou `*`) |
| `TELEGRAM_TOKEN` | bot | | token do BotFather |
| `TELEGRAM_CHATS` | bot | | IDs permitidos, separados por vÃ­rgula |
| `RESPONDER_CMD` | bot, voz | vazio | comando que responde texto livre |
| `STT_CMD`, `TTS_CMD`, `GRAVAR_CMD`, `CEREBRO_API` | voz | | ver [docs/voz.md](docs/voz.md) |

Gere um token forte: `openssl rand -hex 24`.

## 3. Conferir

```bash
npm test
```

Se tudo passar, o ambiente estÃ¡ pronto. Os testes usam uma cÃ³pia de `test/fixture/` e nunca tocam no seu cÃ©rebro.

## 4. Subir a API

```bash
npm run api
# [api] cÃ©rebro: /caminho/para/meu-cerebro
# [api] escutando em http://127.0.0.1:4650
# [api] token: exigido Â· escrita: desligada Â· cors: desligado
```

Teste: `curl http://127.0.0.1:4650/saude`.

Com escrita: `CEREBRO_ESCRITA=1 npm run api`.

## 5. Subir o bot

```bash
npm run bot
# [bot] @seu_bot Â· cÃ©rebro: /caminho/para/meu-cerebro
# [bot] chats permitidos: 1 Â· escrita: desligada Â· responder: busca
```

Mande `/start` no chat. Se nada acontecer, confira se o ID do chat estÃ¡ em `TELEGRAM_CHATS`.

## 6. Como serviÃ§o (systemd, Linux)

Um serviÃ§o por processo. Substitua `usuario` e os caminhos.

`~/.config/systemd/user/cerebro-api.service`:

```ini
[Unit]
Description=cerebro-integra API
After=network.target

[Service]
WorkingDirectory=/home/usuario/cerebro-integra
EnvironmentFile=/home/usuario/cerebro-integra/.env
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
EnvironmentFile=/home/usuario/cerebro-integra/.env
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
loginctl enable-linger $USER     # para os serviÃ§os subirem sem sessÃ£o aberta
```

O `EnvironmentFile` aceita o mesmo formato do `.env` (sem `export`, sem aspas obrigatÃ³rias).

## 7. ImportaÃ§Ãµes agendadas (cron)

```cron
# toda noite Ã s 23h: catÃ¡logo â†’ fontes/, e registra a execuÃ§Ã£o na rotina
0 23 * * * cd /home/usuario/cerebro-integra && node importadores/importar-json.mjs /dados/catalogo.json --config mapas/catalogo.json >> /home/usuario/logs/importar.log 2>&1
```

A receita completa com registro em `rotinas/registro.md` estÃ¡ em [docs/receitas.md](docs/receitas.md).

## Atualizar

```bash
git pull
npm test
systemctl --user restart cerebro-api cerebro-bot
```

## Desinstalar

Pare os serviÃ§os, remova a pasta. O cÃ©rebro nÃ£o Ã© alterado pela instalaÃ§Ã£o: o kit sÃ³ grava em `fontes/`, `decisoes/registro.md` e `rotinas/registro.md`, e sÃ³ quando vocÃª pede.

---

## InstruÃ§Ãµes para o agente

Se vocÃª Ã© um agente (Claude Code, Codex ou similar) instalando este kit para o usuÃ¡rio, siga esta sequÃªncia sem pular etapas. NÃ£o peÃ§a confirmaÃ§Ã£o para o que jÃ¡ estÃ¡ decidido aqui.

1. **Localize o cÃ©rebro.** Procure uma pasta com `AGENTS.md` ou `CLAUDE.md` e a seÃ§Ã£o `## Mapa de rotas`. Se nÃ£o existir, pare e diga ao usuÃ¡rio que precisa instalar o astra-2cerebro primeiro (https://github.com/linnoff88-dev/astra-2cerebro). NÃ£o crie um cÃ©rebro por conta prÃ³pria.
2. **Confira o Node.** `node --version` deve ser 20 ou superior. Se nÃ£o for, informe e pare.
3. **Clone** em uma pasta irmÃ£ do cÃ©rebro (ou em `apps/cerebro-integra` dentro dele): `git clone https://github.com/linnoff88-dev/cerebro-integra.git`.
4. **Crie o `.env`** a partir de `.env.exemplo`. Preencha `CEREBRO_DIR` com o caminho absoluto do cÃ©rebro. Gere `CEREBRO_TOKEN` com `openssl rand -hex 24`. Deixe `CEREBRO_ESCRITA=0` atÃ© o usuÃ¡rio pedir escrita. Nunca imprima o conteÃºdo do `.env` na conversa.
5. **Rode `npm test`** e confirme `fail 0`. Se falhar, mostre sÃ³ as linhas de erro, nÃ£o o log inteiro.
6. **Suba a API** em segundo plano (`npm run api`) e confirme `GET /saude` respondendo `{"ok": true}`.
7. **Registre a conexÃ£o no cÃ©rebro.** Adicione uma linha em `conexoes.md` na tabela de sistemas, domÃ­nio "Conhecimento / arquivos" ou "ComunicaÃ§Ã£o", ferramenta `cerebro-integra (API local)`, mecanismo `script`, autenticaÃ§Ã£o `token no .env`, e a data de hoje em "Ãšltima leitura OK". Crie `referencias/cerebro-integra-api.md` com as rotas (copie a tabela de `docs/api.md`) e o comando para subir. Use o `/vincular` do kit se estiver disponÃ­vel para adicionar a rota no manual.
8. **SÃ³ se o usuÃ¡rio pedir o bot:** peÃ§a o token do BotFather e o ID do chat (explique como obter conforme `docs/telegram.md`), preencha `TELEGRAM_TOKEN` e `TELEGRAM_CHATS`, suba com `npm run bot` e peÃ§a ao usuÃ¡rio para mandar `/start`.
9. **SÃ³ se o usuÃ¡rio pedir importaÃ§Ã£o:** escreva o mapa de campos em um arquivo `mapas/<nome>.json` (formato em `docs/importadores.md`), rode com `--simular` primeiro, mostre a lista de arquivos que seriam criados, e sÃ³ entÃ£o rode de verdade. Depois, se for recorrente, crie a rotina com o `/rotina` do kit e agende o cron com `POST /rotina/execucao` ao final (receita 3 em `docs/receitas.md`).
10. **Relate** em trÃªs linhas: onde estÃ¡ o kit, o que estÃ¡ rodando (API, bot), e o que ficou registrado no cÃ©rebro. NÃ£o repita a documentaÃ§Ã£o.

Regras inviolÃ¡veis: nÃ£o edite arquivos do cÃ©rebro fora de `conexoes.md`, `referencias/` e do manual (rota); nÃ£o ligue `CEREBRO_ESCRITA=1` nem `CEREBRO_HOST` sem pedido explÃ­cito; nÃ£o versione `.env`; nÃ£o exponha tokens em logs, commits ou mensagens.
