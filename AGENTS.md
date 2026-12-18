# AGENTS.md

Instrucciones para agentes y desarrolladores que trabajen en este repositorio.

## Alcance

Este proyecto es un sitio web estático (`index.html`) desplegado en Vercel bajo el
proyecto `hack_0x1` y conectado al repositorio `alternock/web_hack_0x1`.

## Regla principal: CSS3 con estrategia BEM

**Siempre que se ejecuten tareas o acciones de UI sobre `index.html`, verificar que
el CSS3 siga la estrategia BEM (Block Element Modifier).** No se debe dar por válido
ningún cambio visual que introduzca clases fuera de esta convención.

### Estructura BEM

- **Bloque (`block`)**: entidad independiente con sentido propio.
  - Ej.: `.hero`, `.card`, `.btn`, `.acciones`.
- **Elemento (`block__element`)**: parte dependiente de un bloque; nunca existe
  suelto fuera de él.
  - Ej.: `.hero__face`, `.hero__title`, `.hero__tagline`, `.card__num`, `.card__title`.
- **Modificador (`block--modifier` o `block__element--modifier`)**: variante de
  estado o apariencia.
  - Ej.: `.btn--primary`, `.card--highlighted`.

### Convención de nombres

```css
/* Bloque */
.hero { ... }

/* Elemento dentro del bloque */
.hero__face { ... }
.hero__title { ... }
.hero__title-accent { ... }
.hero__tagline { ... }

/* Modificador */
.hero__face--terminal { ... }
.btn--primary { ... }
```

### Ejemplos aplicados a `index.html`

| Clase actual / selector | Forma BEM esperada |
| --- | --- |
| `.hero pre.face` | `.hero__face` |
| `.hero h1` | `.hero__title` |
| `.hero h1 span` | `.hero__title-accent` |
| `.hero p.tagline` | `.hero__tagline` |
| `.btn` | `.btn` / `.btn--primary` |
| `.acciones` | `.acciones` (bloque) |
| `.card` | `.card` (bloque) |
| `.card .num` | `.card__num` |
| `.card h3` | `.card__title` |
| `.card p` | `.card__text` |

### Prohibiciones

- No usar selectores anidados profundos (ej. `.hero h1 span`) para dar estilo.
- No combinar clases de bloques distintos para lograr un efecto visual.
- No usar IDs para estilizar.
- No agregar clases genéricas ambiguas (`title`, `text`, `box`) sin prefijo de bloque.

### Checklist antes de aprobar cambios en `index.html`

- [ ] Toda clase nueva sigue `block`, `block__element` o `block__element--modifier`.
- [ ] Los selectores de elemento se reemplazan por clases BEM explícitas.
- [ ] Los estilos existentes se normalizan a BEM antes de aplicar cambios visuales.
- [ ] El diseño se mantiene minimalista (sin reglas redundantes ni exceso de efectos).
- [ ] Se revisa el resultado en desktop y mobile.

## Estándar de commits: Conventional Commits

**Todos los commits del repositorio deben usar Conventional Commits, sin excepciones.**
Esta regla aplica también a los commits creados por agentes.

### Formato

```
<tipo>(<alcance opcional>): <descripción en imperativo y minúsculas>
```

Ejemplos reales del proyecto:

```
feat: add red team landing page with ASCII pirate hero
docs: add AGENTS.md with BEM guidelines for index.html
docs: document Conventional Commits in AGENTS.md
style: refactor index.html classes to BEM naming
fix: correct hero alignment on mobile
```

### Tipos permitidos

| Tipo | Uso |
| --- | --- |
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bugs |
| `docs` | Cambios de documentación |
| `style` | Cambios de formato/estilos sin cambio de lógica |
| `refactor` | Reestructuración de código sin cambio funcional |
| `perf` | Mejora de rendimiento |
| `test` | Pruebas |
| `chore` | Mantenimiento, dependencias, tareas |
| `ci` | Configuración de integración continua |
| `build` | Sistema de build o despliegue |
| `revert` | Reversión de un commit previo |

### Reglas

- La descripción se escribe en modo imperativo ("add", "fix", "update"), en
  minúsculas y sin punto final.
- El alcance es opcional y se escribe entre paréntesis, p. ej. `docs(agents):`.
- Para cambios incompatibles se usa `!` antes de los dos puntos o un footer
  `BREAKING CHANGE: <descripción>`.
- Un commit puede incluir un cuerpo separado por una línea en blanco para explicar
  el motivo y el impacto del cambio.
- No se usan mensajes genéricos como `update`, `changes` o `WIP`.

## Workflow de testing UI/UX con playwright-cli (modo headed)

**Cada vez que exista una modificación de UI/UX en cualquier página HTML del
proyecto, se debe realizar un testing con `playwright-cli` en modo `headed`
(navegador visible) antes de aprobar el push.** Aplica a todos los archivos
`*.html`, no solo a `index.html`.

### Comandos base

```bash
# Abrir en modo headed (obligatorio)
playwright-cli open https://hack0x1.vercel.app --headed

# Verificación desktop
playwright-cli resize 1920 1080
playwright-cli snapshot
playwright-cli console
playwright-cli screenshot --filename=desktop.png

# Verificación mobile
playwright-cli resize 375 812
playwright-cli snapshot
playwright-cli console
playwright-cli screenshot --filename=mobile.png

# Cerrar la sesión al terminar
playwright-cli close
```

Para una emulación móvil más realista se puede abrir una sesión aparte con
`playwright-cli open https://hack0x1.vercel.app --headed --mobile`.
Las sesiones `headed` permanecen abiertas; las `headless` se cierran solas tras
una hora de inactividad.

### Qué verificar

- Render correcto en desktop y mobile (sin desbordamientos ni elementos ocultos).
- Interacciones: botones, enlaces, menús y formularios.
- Consola del navegador sin errores (`playwright-cli console`).
- Cumplimiento de BEM en el CSS3 (ver sección anterior).
- Que el cambio no rompa lo ya desplegado en Vercel.

### Resultado del testing

- **Si pasa:** se aprueba la tarea, se hace el commit con Conventional Commits y
  se ejecuta el push.
- **Si falla:** NO se aprueba ni se hace push. Se crea de inmediato una **issue
  nueva en GitHub** con el bug, error o bloqueador ("stopper"):

```bash
gh issue create --repo alternock/web_hack_0x1 \
  --title "fix: <descripción corta del fallo>" \
  --body "## Pasos para reproducir\n...\n\n## Esperado vs obtenido\n...\n\n## Evidencia\n- screenshot: ...\n- consola: ...\n\n## Relacionado\nIssue/tarea original: #..."
```

La issue debe incluir pasos para reproducir, resultado esperado vs. obtenido,
evidencia (screenshots o logs de playwright-cli) y referencia cruzada a la
tarea original. Ningún cambio de UI/UX se pushed sin pasar este testing.