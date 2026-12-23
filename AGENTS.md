# Inazuma Draft — instrucciones del proyecto

Juego fan de Inazuma Eleven: draft de 11 jugadores, torneo FFI, club, minijuegos y modos de duelo. Es un fork de [thomaslekieffre/inazuma-draft](https://github.com/thomaslekieffre/inazuma-draft), ya muy distinto. React 19, TypeScript, Vite 6, Tailwind 3 y Supabase; se publica en Vercel. Textos de la app en español, francés e inglés; documentación y commits, en español.

- `src/components/` (por modo: `futdraft`, `minigames`, `modes`, `club`, `hub`, `admin`…), `src/lib/` (reglas), `src/engine/sim.ts` (simulación), `src/data/` y `src/i18n/translations.ts`.
- `tools/db/`: Python que genera las cartas. `tools/balance`, `minigames`, `dojo`, `fusion`, `expedition`: pruebas y simulaciones.
- `data/`: fuentes y ajustes a mano (`overrides.json`, `technique_balance*.json`). `supabase/`: SQL generado.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca `supabase/`, el panel `admin` o los datos guardados de la gente; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `docs/balance-guide.md`: cómo funciona el balance y dónde se toca cada cosa. Empieza aquí si cambias números.
- `docs/duelo.md` y `docs/fatal-sim.md`: los duelos. `docs/balance-tp.md`: coste de las técnicas.
- `docs/plan-modos.md`, `plan-app.md`, `TODO-app.md`, `ideas-modos.md`: planes. El resto de `balance-tecnicas-*.md` son tablas largas: busca la parte, no las leas enteras.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Las reglas del juego van en `src/lib/` o `src/engine/`, sin React, para poder probarlas desde `tools/`.
- Un texto nuevo se añade en los tres idiomas de `src/i18n/translations.ts`.
- `supabase/seed.sql` y `technique_balance.sql` se generan: cambia la fuente en `data/` o `tools/db/` y vuelve a generarlos.
- Un número de balance se cambia con su simulación delante (`npm run balance`), no a ojo.
- Respeta los créditos y la licencia de los datos del `README.md`.
- Es un fork: con `gh` usa siempre `-R ale-dm/inazuma-draft`, o la PR y las issues irían al proyecto original, que es de otra persona.

## Comprobar

`nice -n 19 npm run check`: tipos, compilación y pruebas de minijuegos, dojo y expedición.

`npm run test:fusion` falla desde antes (2026-12-23) y por eso no está incluido: si trabajas en fusiones, arréglalo primero.

## Antes de dar un cambio por terminado

- ¿Funciona la partida de alguien que ya tenía datos guardados en el navegador?
- ¿Un enlace con semilla sigue dando los mismos sorteos?
- ¿Está en los tres idiomas, en claro y oscuro, y en móvil?
- Una prueba del caso que puede romperlo y `npm run check` en verde.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- **Un push a `main` que cambie `supabase/` recarga la base de datos real.** Avisa siempre que una PR lo toque.
- La clave de Supabase del código es la pública; cualquier otra es un secreto.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`. Subir a `main` publica la web y puede recargar la base de datos: solo si se pide.
