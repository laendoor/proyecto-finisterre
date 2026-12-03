# ADR-008: UI kit Mantine y paleta Petróleo + Pantone 187

**Estado:** Aceptado
**Fecha:** 2026-12-03

## Contexto

ADR-003 fijó el frontend como "Next.js + React + shadcn/ui", pero shadcn/ui nunca se
adoptó: la web se construyó con `radix-ui` (primitivas headless, sin estilo) y componentes
estilados a mano con Tailwind 4. #120 consolidó esa base con una paleta propia (menta,
celeste, `sage`) y eligió Radix para los primitivos (#120 D6).

El resultado funciona, pero cada componente nuevo pide trabajo de diseño, y la app se ve
como un prototipo. Lean no hace front en su día a día y no va a invertir en tunear UI: lo
que hace falta es un kit que quede bien al instalarlo, con el estilo concentrado en un solo
lugar, para no tener que volver a ocuparse.

Además, la identidad visual tiene que remitir a la UNQ. El color institucional es el
Pantone 187 C, un rojo, y en una UI el rojo significa error: no puede ser el color de los
botones.

## Decisión

**UI kit: Mantine 9** (`@mantine/core` + `@mantine/hooks`). Se verificó la compatibilidad
el 2026-12-03: `@mantine/core` 9.8.3 pide `react ^19.2.0`, y el template oficial de Mantine
para App Router usa `next 16.4.6` + `react 19.3.1`, el mismo stack de Académika.

**Tailwind y Radix salen por completo.** Un solo sistema de estilo: el layout se arma con
los componentes de Mantine (`AppShell`, `Stack`, `Group`, `Grid`) y sus style props.

**Nada de CSS propio.** Todo ajuste visual va al `theme` (colores, tipografía, defaults por
componente vía `theme.components`), nunca a una pantalla. El `theme` es la fuente de verdad
del diseño.

**Paleta Petróleo**, con rampas de 10 tonos generadas en OKLCH desde cada ancla:

| Color Mantine | Ancla     | Rol                                                         |
| ------------- | --------- | ----------------------------------------------------------- |
| `primary`     | `#0F6E73` | Verde petróleo: acciones, links, foco, navegación activa    |
| `red`         | `#B01C2E` | Pantone 187 C: identidad UNQ **y** error / acción peligrosa |
| `gray`        | hue 200   | Neutro levemente azulado; se pisa el `gray` de Mantine      |
| `green`       | `#2B8A3E` | Éxito                                                       |
| `yellow`      | `#A16207` | Aviso                                                       |
| tinta         | `#111718` | Texto principal y barra superior                            |

- `primaryShade: 7` (`#0F6E73`): con texto blanco da 6.00:1, AA.
- `autoContrast: true`: Mantine elige texto blanco o tinta según el relleno.
- El 187 viene del manual de la UNQ (RGB 176/28/46 = `#B01C2E`) y cae justo en `red[7]`,
  el tono que Mantine usa para rellenos de error con `primaryShade: 7`. Contra blanco da
  6.88:1.
- **Un solo rojo en el sistema**: el de error es el institucional. Es la misma lógica que
  #120 aplicó con verde = éxito: si conviven dos rojos parecidos, el usuario no sabe cuál
  es alarma.
- El petróleo es el complementario del 187: los dos se distinguen sin esfuerzo.
- Se pisa `gray` porque los componentes de Mantine lo leen internamente (bordes, texto
  atenuado). Sin eso, el neutro queda en gris frío, desparejo con la marca.
- Barra superior neutra (tinta).

**Tipografía:** se mantienen Libre Franklin (texto) y JetBrains Mono (técnico), de #120.
La escala de tamaños es la de Mantine.

**Gráficos:** `@mantine/charts` (sobre Recharts), a partir de #162.

**Workspace:** `react-resizable-panels` se mantiene para los tres paneles; Mantine no
tiene paneles redimensionables.

**Sin dark mode.** El `theme` define la rampa `dark`, pero la app fuerza el esquema claro.

## Alternativas consideradas

- **shadcn/ui**: mismo stack que el actual (Radix + Tailwind), migración gradual. Descartada
  porque su estética por defecto es básica y necesita trabajo de diseño front para no
  parecer un prototipo.
- **MUI**: completo y estable, pero pesado, con una estética muy de Google y el DataGrid
  avanzado pago. Descartada.
- **HeroUI**: basado en Tailwind y atractivo de entrada, pero con una comunidad y un
  ecosistema chicos. Descartada.
- **Mantine con Tailwind para layout**: deja dos sistemas de estilo y la duda de dónde va
  cada ajuste. Descartada.
- **Paletas Pizarra, Grafito y Menta (#120)**, con 187 de identidad: comparadas en el
  [laboratorio de paletas](https://claude.ai/artifact/JJ5AvNGHSRaPrt4T63Pg9K). Petróleo ganó
  por contraste cromático con el 187.
- **Rojo de error propio**: queda a ΔE 14 del 187, en el límite de confundirse. Descartado.

## Consecuencias

- Reemplaza la fila Frontend de ADR-003 y #120 D6. La paleta, los roles y las reglas de
  `docs/DESIGN.md` (de #120) quedan reemplazados; se conservan las tipografías.
- La migración es total: todas las pantallas y los componentes propios (`Modal`, `Tabs`,
  `Combobox`, `Pagination`) se reescriben o se reemplazan por los de Mantine.
- El 187 aparece en los errores y en las acciones destructivas. Es deliberado, y el costo
  es que el color institucional también señala problemas.
- Los bordes de input (`gray[4]`, 2.00:1) siguen por debajo del 3:1 de WCAG 1.4.11, igual
  que el default de Mantine y que la paleta de #120. Si hace falta subirlos, el escalón
  que cumple es `gray[5]` (3.10:1).
- El dark mode queda a un cambio de configuración más su QA de contrastes; no hay que
  rediseñar.
