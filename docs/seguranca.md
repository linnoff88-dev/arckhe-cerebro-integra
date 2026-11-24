# SeguranÃ§a

O cÃ©rebro guarda quem vocÃª Ã©, o que decide, com quem trabalha. Este kit Ã© a porta para fora dele; entÃ£o a porta vem trancada por padrÃ£o e cada abertura Ã© explÃ­cita.

## Modelo de ameaÃ§a

| Risco | ProteÃ§Ã£o |
|---|---|
| AlguÃ©m na rede local lÃª seu cÃ©rebro pela API | Escuta sÃ³ em `127.0.0.1`. `CEREBRO_HOST` precisa ser definido de propÃ³sito. |
| AlguÃ©m com acesso Ã  porta lÃª sem autorizaÃ§Ã£o | `CEREBRO_TOKEN`: `Authorization: Bearer`, comparaÃ§Ã£o em tempo constante. SÃ³ `/saude` fica aberta. |
| Um cliente mal-intencionado lÃª arquivos fora do cÃ©rebro (`../../.ssh/id_rsa`) | `resolverCaminhoSeguro`: rejeita absoluto, `..`, `%2e%2e`, e resolve symlinks (`realpath`) exigindo que o destino esteja dentro da raiz. SÃ³ `.md` e `.txt`. |
| Um cliente sobrescreve ou apaga notas | Escrita desligada por padrÃ£o (`CEREBRO_ESCRITA=1` para ligar). Mesmo ligada, sÃ³ anexa: `gravarFonte` usa `flag: 'wx'` (falha se existe), decisÃµes e execuÃ§Ãµes sÃ£o adicionadas, nunca editadas. NÃ£o hÃ¡ rota de apagar nem de editar. |
| Corpo gigante derruba o processo | POST limitado a 1 MB (`413`). |
| Um site qualquer chama a API pelo seu navegador | CORS desligado. `CEREBRO_CORS=<origem>` libera uma origem; `*` sÃ³ em desenvolvimento. |
| Um desconhecido conversa com o bot | `TELEGRAM_CHATS` obrigatÃ³rio; chats fora da lista sÃ£o ignorados **em silÃªncio** (o bot nÃ£o confirma que existe). Sem a lista, o bot se recusa a subir. |
| O token do Telegram vaza em log ou erro | `ocultarToken` passa por toda mensagem de erro; a URL da Bot API (que contÃ©m o token) nunca Ã© impressa. |
| `.env` vai parar no git | `.gitignore` jÃ¡ exclui `.env` e `.env.*` (menos `.env.exemplo`). |
| Token colado dentro do workflow n8n | O exemplo usa `$env.CEREBRO_TOKEN`; o teste do repositÃ³rio falha se aparecer um `Bearer <literal>`. |
| `RESPONDER_CMD` executa o que a mensagem manda | A pergunta vai por **stdin**, nÃ£o por argumento de shell; o comando Ã© fixo (do `.env`). Ainda assim, o comando tem os seus poderes: use um agente em modo somente leitura quando o bot estiver em grupo. |

## O que o kit nunca faz

- NÃ£o lÃª nem imprime o `.env`.
- NÃ£o edita `wiki/`, `contexto/`, `AGENTS.md`/`CLAUDE.md`. SÃ³ grava em `fontes/`, `decisoes/registro.md` e `rotinas/registro.md`, e sÃ³ quando a escrita estÃ¡ ligada.
- NÃ£o chama nenhum modelo de linguagem nem serviÃ§o externo por conta prÃ³pria. As Ãºnicas conexÃµes de saÃ­da sÃ£o a Bot API do Telegram (quando o bot estÃ¡ ligado) e o que vocÃª configurar em `RESPONDER_CMD`/`STT_CMD`/`TTS_CMD`.
- NÃ£o sobrescreve arquivo existente.

## RecomendaÃ§Ãµes por cenÃ¡rio

**SÃ³ eu, na minha mÃ¡quina.** PadrÃµes. Sem token Ã© aceitÃ¡vel porque sÃ³ processos locais alcanÃ§am `127.0.0.1`, mas um token custa nada: `openssl rand -hex 24`.

**API para um site ou app que roda em outro servidor.** NÃ£o abra a porta direto. OpÃ§Ãµes, da melhor para a pior:

1. TÃºnel SSH ou VPN (WireGuard, Tailscale) e API continua em loopback.
2. Proxy reverso com HTTPS (Caddy, nginx) na frente, `CEREBRO_HOST=127.0.0.1` e o proxy na mesma mÃ¡quina, token obrigatÃ³rio.
3. `CEREBRO_HOST=0.0.0.0` com token, sÃ³ em rede privada.

**Site no navegador chamando a API.** O token nÃ£o pode ir para o navegador. Chame a API do seu backend, ou gere uma cÃ³pia pÃºblica (`exportar-wiki.mjs --sem-corpo`) e sirva o JSON estÃ¡tico.

**Bot em grupo.** `CEREBRO_ESCRITA=0` a menos que confie em todos os membros: qualquer um do grupo pode `/fonte` e `/decisao`. Com `RESPONDER_CMD`, use um agente sem permissÃ£o de escrita.

**Importadores em cron.** Rodam como o seu usuÃ¡rio, com acesso Ã  pasta. Use `--simular` na primeira vez e confira a lista.

## Checklist antes de expor qualquer coisa

- [ ] `CEREBRO_TOKEN` definido e forte.
- [ ] `CEREBRO_ESCRITA` sÃ³ onde precisa.
- [ ] `CEREBRO_HOST` continua `127.0.0.1` (ou hÃ¡ proxy/tÃºnel).
- [ ] `TELEGRAM_CHATS` sÃ³ com IDs que vocÃª reconhece.
- [ ] `.env` fora do git (`git status` nÃ£o mostra).
- [ ] CÃ©rebro versionado? RepositÃ³rio **privado**.

## Relatar um problema

Abra uma issue em https://github.com/linnoff88-dev/cerebro-integra sem incluir tokens, caminhos pessoais nem conteÃºdo do cÃ©rebro.
