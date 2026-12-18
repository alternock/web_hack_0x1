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
