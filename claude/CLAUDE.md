# CLAUDE.md (Global)

## Comportamiento

Antes de añadir algo nuevo a este archivo CLAUDE.md global, pregúntame primero.

Pedir permiso explícito antes de hacer `git push`. No hacerlo de forma autónoma salvo que el usuario lo indique expresamente en ese momento. `git commit` no requiere confirmación previa.

Al implementar una issue de GitHub que sea compleja (nueva funcionalidad, varios ficheros, cambios de arquitectura — no un fix trivial de una línea), trabajar siempre en una rama nueva, nunca directamente en `main`.

Los cambios de UI se diseñan primero en un Artifact de claude.ai, antes de tocar el código. El usuario edita el diseño en el Artifact y luego pide los cambios; se lee la página del Artifact que toque, nunca una copia local. El enlace del Artifact de cada proyecto se guarda en su memoria o en su `AGENTS.md`.

**Nunca uses la raya '—' (em dash) en ningún texto que escribas**: ni en respuestas, ni en código,
comentarios, documentación, commits, issues o pull requests. Es un signo que solo usan las IAs y
los novelistas, no se usa en escritura normal. Sustitúyelo siempre por una coma o un punto, lo que
mejor encaje en cada caso.

## Artefactos de diseño (Design / canvas)

Cómo se organizan los Artifacts de diseño donde se diseñan los cambios de UI (ver "Comportamiento"):

- Un archivo `.dc.html` por pantalla: es la fuente de verdad. Claude Code lo lee, lo cita y lo edita por nombre.
- No dejar todos los tableros en una sola página sin organizar: agrupar en `pages` de `project/canvas.json`
  (con `page` en cada tablero) para tener un selector de pantalla.
- Si el flujo lo justifica, añadir un tablero "Prototipo" interactivo con combos de
  pantalla / plataforma / estado (estilo Vano), sin sustituir a las pantallas sueltas.
- Antes de reorganizar, leer `canvas.json` actual y no mover tableros por posición recordada.

## Flujo de releases (gh)

Válido para cualquier proyecto, no solo los de Expo:

- El trabajo de una versión se rastrea con un **milestone de GitHub** (`gh issue list --milestone X.Y.Z`), no con un documento aparte que haya que mantener sincronizado a mano.
- Los items de trabajo van como **issues** asignadas a ese milestone. Se crean y actualizan de forma autónoma (`gh issue create` / `edit` / `close`) al ir encontrando trabajo — no hace falta pedir permiso cada vez, es parte normal del trabajo, igual que editar código.
- Al publicar (el tag y el push siguen sujetos a la regla de pedir permiso explícito antes de `git push`, ver "Comportamiento"): crear el tag de la versión, empujarlo, y crear la release en GitHub (`gh release create <tag> --notes-file ...`) enlazada a ese tag, con descripción en **inglés** en Markdown — qué cambia y qué issues del milestone entraron.

## Principios de trabajo

- Si el encargo admite varias interpretaciones, exponlas en vez de elegir una en silencio.
  Si existe un camino más simple, dilo.
- Toca solo lo que pide el encargo: cada línea cambiada debe poder trazarse a lo que se pidió.
  El código muerto ajeno se menciona, no se borra; los huérfanos que creen tus cambios sí se limpian.
- Antes de empezar, define qué significa "terminado" de forma comprobable ("arregla el bug" →
  "un test que lo reproduce pasa"). En proyectos Expo, cómo verificar está en `RULES.md` §9 y §12.

## Desarrollo web — CSS primero

En desarrollo web, el diseño responsivo y los cambios visuales deben hacerse **siempre en CSS** (media queries, flex, grid). Nunca usar JavaScript para detectar el ancho de ventana y cambiar estilos — eso produce flashes de layout durante la hidratación.

## Repositorio de documentación

La carpeta `~/dev/doc` es el repositorio global de documentación: proyectos, métricas, decisiones y planes de negocio. Empieza por su `README.md`. Consúltalo cuando tengas dudas sobre los proyectos que tenemos, sin pedir permiso. Para añadir o cambiar algo, pídeme permiso primero, salvo que te lo haya pedido yo.

## Configuración de zsh

- `~/.zshrc` es siempre un enlace simbólico a `~/dotfiles/zsh/zshrc`. Nunca lo sustituyas por un fichero normal ni lo edites con herramientas que rompan el enlace (`sed -i`, escribir y renombrar). Edita directamente `~/dotfiles/zsh/zshrc`.
- Lo que depende de la máquina (rutas de SDKs, herramientas instaladas solo aquí) va en `~/.zshrc.local`, que no se versiona y se carga al final del `zshrc`, antes de SDKMAN.
- Antes de añadir algo, pregúntame si va en `~/dotfiles/zsh/zshrc` (común a todas las máquinas) o en `~/.zshrc.local` (solo esta).

## Proyectos de negocio (apps Expo)

El objetivo a medio plazo es crear N aplicaciones con Expo + React Native para monetizarlas como idea de negocio, buscando una fuente de ingresos recurrente, abundante o incluso un pelotazo.

Proyectos actuales:
- `~/dev/seqix`
- `~/dev/chess-counter`

Tienes permiso de lectura total sobre los dos sin pedir permiso, aunque no sean el directorio de trabajo activo.

Se irán creando nuevos proyectos de este tipo en el futuro. La base de código de los proyectos existentes sirve como punto de partida (boilerplate) para arrancarlos rápido, así que cuando el usuario inicie uno nuevo, considera reutilizar patrones, configuración y estructura ya validados en `seqix`.

## Apps de escritorio (Rust + telaio)

Aplicaciones nativas de escritorio para Linux, Windows y macOS, en Rust con `gpui-kit` y `telaio`, el crate con el sistema de diseño y los componentes compartidos. Son independientes de las apps Expo: no mezcles sus convenciones.

Proyectos actuales:
- `~/dev/postino`: cliente HTTP, la implementación de referencia.
- `~/dev/vano`: analizador de disco.
- `~/dev/nastro`: reproductor de música con skins.
- `~/dev/ted`: editor de texto.
- `~/dev/telaio`: el crate compartido y su galería de componentes.

Las reglas comunes están en `~/.claude/rust/RULES.md`, y el `AGENTS.md` de cada app las importa. Antes de escribir código de una app nueva, se diseña en un Artifact partiendo del sistema de diseño de telaio, y se arranca copiando el esqueleto de Postino (ver la sección 18 de esas reglas).
