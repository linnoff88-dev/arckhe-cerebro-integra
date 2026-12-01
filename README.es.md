ï»¿# cerebro-integra

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**Kit de integraciêÂ³n del segundo cerebro.** Conecta una carpeta de Markdown creada por [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) con los sistemas que ya tienes: un bot de Telegram, un sitio o una app (API HTTP local), bases de datos y catêÂ¡logos (importadores), automatizaciones (n8n) y voz.

Node.js 20 o superior. **Cero dependencias npm.** Todo en portuguêÂ©s de Brasil.

## El problema

El segundo cerebro funciona muy bien desde la terminal: abres Claude Code o Codex en la carpeta, y el agente lee `contexto/`, `wiki/`, `decisoes/` y responde con lo que sabe de ti.

Pero la vida no ocurre en la terminal. La pregunta llega por Telegram, en el autobêÂºs. El sitio de tu empresa necesita mostrar el catêÂ¡logo de la wiki. La base de datos genera registros nuevos cada noche que deberêÂ­an convertirse en notas en `fontes/`. Una automatizaciêÂ³n en n8n quiere consultar tus prioridades antes de decidir quêÂ© hacer. Quieres preguntar en voz alta y escuchar la respuesta.

Sin un puente, cada una de estas integraciones se convierte en un script improvisado que lee archivos directamente, sin controles de seguridad y sin respetar las convenciones del cerebro (nombres de archivo, frontmatter, registros). **cerebro-integra** es ese puente, bien hecho y disponible para todas esas conexiones.

## Mapa de adaptadores

```
                    ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                    ê¢ââ         tu segundo cerebro           ê¢ââ
                    ê¢ââ  contexto/  wiki/  fontes/  decisoes/ ê¢ââ
                    ê¢ââ  projetos/  conexoes.md  rotinas/     ê¢ââ
                    ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                                       ê¢ââ
                            ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                            ê¢ââ   lib/cerebro.mjs   ê¢ââ  ê¢â Â nêÂºcleo: localizar, buscar,
                            ê¢ââ  (lectura segura +  ê¢ââ    leer con bloqueo de traversal,
                            ê¢ââ   escritura anexa) ê¢ââ    guardar fuente, decisiêÂ³n y ejecuciêÂ³n
                            ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
          ê¢ââ              ê¢ââ             ê¢ââ             ê¢ââ              ê¢ââ
   ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
   ê¢ââ api/        ê¢ââ ê¢ââ telegram/ ê¢ââ ê¢ââimportadoresê¢ââ ê¢ââ n8n/      ê¢ââ ê¢ââ voz/        ê¢ââ
   ê¢ââ servidor    ê¢ââ ê¢ââ bot       ê¢ââ ê¢ââ json, csv, ê¢ââ ê¢ââ flujo-    ê¢ââ ê¢ââ voz.sh      ê¢ââ
   ê¢ââ HTTP JSON   ê¢ââ ê¢ââ long poll ê¢ââ ê¢ââ carpeta,   ê¢ââ ê¢ââ ejemplo   ê¢ââ ê¢ââ STTê¢â âAPIê¢â âTTS ê¢ââ
   ê¢ââ 127.0.0.1   ê¢ââ ê¢ââ comandos  ê¢ââ ê¢ââ exportar   ê¢ââ ê¢ââ webhook   ê¢ââ ê¢ââ por env     ê¢ââ
   ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢ââ              ê¢ââ             ê¢ââ             ê¢ââ              ê¢ââ
     sitio / app     Telegram     banco / CSV /     n8n / Make    micrêÂ³fono /
     / panel                      hoja de cêÂ¡lculo /                altavoz
                                  carpeta
```

| Adaptador | Archivo | QuêÂ© hace |
|---|---|---|
| API HTTP local | `api/servidor.mjs` | Expone el cerebro en JSON (`/buscar`, `/contexto`, `/prioridades`, `/pagina`, `/projetos`, `/conexoes`, y escritura opcional en `/decisao`, `/fonte`, `/rotina/execucao`). |
| Bot de Telegram | `telegram/bot.mjs` | `/buscar`, `/prioridades`, `/contexto`, `/decisao`, `/fonte`, `/rotina`; el texto libre responde mediante `RESPONDER_CMD` o una bêÂºsqueda. |
| Importar JSON | `importadores/importar-json.mjs` | CatêÂ¡logo o registros ê¢â â una nota por elemento en `fontes/`, con mapeo de campos. Idempotente. |
| Importar CSV | `importadores/importar-csv.mjs` | Lo mismo para hojas de cêÂ¡lculo, con parser propio (comillas, `;`, BOM, CRLF). |
| Importar carpeta | `importadores/importar-pasta.mjs` | Copia `.md`/`.txt` de una carpeta externa con prefijo de fecha y registro. |
| Exportar wiki | `importadores/exportar-wiki.mjs` | `wiki/` ê¢â â un JSON con pêÂ¡ginas, frontmatter, enlaces y diagnêÂ³stico. |
| n8n | `n8n/fluxo-exemplo.json` | Workflow listo: webhook ê¢â â `/buscar` ê¢â â respuesta. |
| Voz | `voz/voz.sh` | STT configurable ê¢â â cerebro ê¢â â TTS configurable. Modo `--texto` para probar sin audio. |

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-cerebro-integra/

## InstalaciêÂ³n en 1 minuto

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-integra.git
cd cerebro-integra
cp .env.exemplo .env          # edite CEREBRO_DIR apontando para o seu cêÂ©rebro
npm test                      # opcional: confere que tudo funciona aqui
npm run api                   # sobe a API em http://127.0.0.1:4650
```

Sin `npm install`: no hay dependencias. Detalles, systemd e instrucciones para el agente en [INSTALAR.md](INSTALAR.md).

## Un ejemplo por adaptador

**API.** Busca en todas las notas:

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

**Telegram.** Con `TELEGRAM_TOKEN` y `TELEGRAM_CHATS` en `.env`:

```bash
npm run bot
```

En el chat: `/prioridades` muestra el trimestre; `/decisao Usar API local | O site consulta a API | Evita duplicar dados` registra en `decisoes/registro.md`; reenviar cualquier mensaje guarda una nota en `fontes/`.

**Importar JSON.** CatêÂ¡logo con mapeo de campos:

```bash
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 340 êÂ· pulados (jêÂ¡ existiam): 0
node importadores/importar-json.mjs catalogo.json --config mapa.json
# criados: 0 êÂ· pulados (jêÂ¡ existiam): 340      ê¢â Â rodar de novo nêÂ£o duplica
```

**Importar CSV.** `node importadores/importar-csv.mjs produtos.csv --config mapa.json`

**Importar carpeta.** `node importadores/importar-pasta.mjs ~/Documentos/notas --prefixo notas`

**Exportar wiki.** `node importadores/exportar-wiki.mjs --saida wiki.json` genera un JSON que tu sitio o tu buscador pueden consumir.

**n8n.** Importa `n8n/fluxo-exemplo.json`, define `CEREBRO_API` y `CEREBRO_TOKEN` en el entorno de n8n y llama al webhook con `{"q": "prioridades"}`.

**Voz.** Sin micrêÂ³fono, para probar el puente:

```bash
TTS_CMD='espeak-ng -v pt-br --stdin' voz/voz.sh --texto "o que sabemos sobre o catêÂ¡logo"
```

## Seguridad

El cerebro contiene datos personales. El kit adopta valores conservadores de forma predeterminada:

- **Loopback.** La API escucha solo en `127.0.0.1`. Para exponerla, se requiere definir explêÂ­citamente `CEREBRO_HOST`; aun asêÂ­, se recomienda usar un proxy con HTTPS.
- **Token.** Si defines `CEREBRO_TOKEN`, todas las rutas (excepto `/saude`) requieren `Authorization: Bearer <token>`, comparado en tiempo constante.
- **Escritura opt-in.** `POST` en la API y los comandos de escritura del bot solo funcionan con `CEREBRO_ESCRITA=1`. Incluso cuando estêÂ¡ habilitada, la escritura siempre es *anexar*: nunca se sobrescribe una fuente existente; a los registros solo se les agregan lêÂ­neas.
- **Chats permitidos.** El bot solo responde a los ID de `TELEGRAM_CHATS`. Sin la lista, no se inicia. Los mensajes de otros chats se ignoran en silencio.
- **Sin traversal.** `/pagina` solo lee `.md`/`.txt` dentro de la raêÂ­z del cerebro; `..`, rutas absolutas, codificadas y enlaces simbêÂ³licos hacia fuera estêÂ¡n bloqueados.
- **Nunca secretos.** El token de Telegram se elimina de cualquier mensaje de error o registro. `.env` estêÂ¡ en `.gitignore`. El workflow de n8n usa `$env.CEREBRO_TOKEN`, nunca un valor literal.
- **CORS desactivado.** Solo se habilita con `CEREBRO_CORS=<origem>`.

MêÂ¡s informaciêÂ³n en [docs/seguranca.md](docs/seguranca.md).

## DocumentaciêÂ³n

- [INSTALAR.md](INSTALAR.md): clonaciêÂ³n, `.env`, API y bot como servicio (systemd), instrucciones para el agente.
- [docs/arquitetura.md](docs/arquitetura.md): cêÂ³mo encajan las piezas y por quêÂ©.
- [docs/api.md](docs/api.md): cada ruta con solicitud y respuesta.
- [docs/telegram.md](docs/telegram.md): BotFather, ID del chat, comandos, `RESPONDER_CMD`.
- [docs/importadores.md](docs/importadores.md): mapeo de campos, ejemplos JSON/CSV, idempotencia.
- [docs/n8n.md](docs/n8n.md), [docs/voz.md](docs/voz.md), [docs/seguranca.md](docs/seguranca.md).
- [docs/receitas.md](docs/receitas.md): tres recetas completas (bot existente, sitio, base de datos ê¢â â wiki cada noche).
- [CHANGELOG.md](CHANGELOG.md).

## Pruebas

```bash
npm test
```

Resultado en 2026-09-07 (Node 24.13.0, Linux):

```
ê¢âÂ¹ tests 73
ê¢âÂ¹ suites 17
ê¢âÂ¹ pass 73
ê¢âÂ¹ fail 0
```

QuêÂ© cubren: nêÂºcleo (bêÂºsqueda sin acentos, lectura con bloqueo de traversal por `..`, rutas absolutas y codificadas, y symlink, fuente idempotente, decisiêÂ³n en el formato del kit, ejecuciêÂ³n de rutina insertada al principio de la tabla), API (todas las rutas en un puerto libre, 401 sin token, 403 sin `CEREBRO_ESCRITA`, 400 con JSON no vêÂ¡lido, CORS), importadores JSON y CSV (archivos esperados en una copia temporal de la fixture, sin duplicados en la segunda ejecuciêÂ³n, parser CSV con comillas/BOM/CRLF/`;`), carpeta (prefijo de fecha, registro, sin duplicados), exportar-wiki (pêÂ¡ginas, enlaces, frontmatter, enlaces rotos y pêÂ¡ginas huêÂ©rfanas), bot (parser de comandos y handler completo sin red, cliente de Telegram con `fetch` falso, ocultaciêÂ³n del token), n8n (JSON vêÂ¡lido, conexiones coherentes, token solo por env) y voz (`bash -n`, `--texto` contra la API en un proceso con `TTS_CMD=cat`, `RESPONDER_CMD`).

## Preguntas frecuentes

**êÂ¿Necesito tener astra-2cerebro instalado?** Necesitas una carpeta con su estructura (al menos `AGENTS.md` o `CLAUDE.md`, `contexto/`, `fontes/`). `test/fixture/` es un cerebro mêÂ­nimo de ejemplo que puedes copiar para probar.

**êÂ¿Funciona con Obsidian u otra carpeta de Markdown?** Funciona para buscar y leer. La escritura sigue las convenciones del kit (`fontes/AAAA-MM-DD-slug.md`, `decisoes/registro.md`, `rotinas/registro.md`); si la carpeta no las tiene, los archivos se crean.

**êÂ¿Puedo exponer la API en internet?** No directamente. ColêÂ³cala detrêÂ¡s de un proxy con HTTPS, usa `CEREBRO_TOKEN` y piensa si realmente lo necesitas: el bot de Telegram y n8n resuelven la mayorêÂ­a de los casos sin abrir un puerto.

**êÂ¿El bot responde a texto libre con IA?** Solo si defines `RESPONDER_CMD` (por ejemplo, `claude -p`, ejecutado en la carpeta del cerebro). Sin eso, el texto libre devuelve resultados de bêÂºsqueda. El kit no llama a ningêÂºn modelo por su cuenta.

**êÂ¿QuêÂ© pasa si la wiki todavêÂ­a no existe?** `/buscar` y `/contexto` funcionan con lo que haya. `exportar-wiki` avisa que falta `wiki/`.

**êÂ¿CêÂ³mo sêÂ© si se ejecutêÂ³ una rutina?** `POST /rotina/execucao` (o `/rotina <id> ok` en el bot) agrega una lêÂ­nea en `rotinas/registro.md`. Esa es la evidencia que busca `/auditar` del kit.

**êÂ¿Windows?** La API, el bot y los importadores funcionan en cualquier sistema con Node 20+. `voz/voz.sh` necesita bash (WSL o Git Bash).

## CrêÂ©ditos y licencia

Construido sobre [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro), el kit de segundo cerebro en Markdown para Claude Code y Codex. Este proyecto reutiliza la estructura de carpetas y las convenciones de archivos del kit; nada mêÂ¡s.

MIT. Copyright (c) 2026 linnoff88-dev.
