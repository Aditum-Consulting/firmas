# aditum-consulting/firmas · congelado

Los generadores de firma de correo y de tarjetas se mudaron a la Oficina,
detrás del login de Microsoft:

- Firma de correo: `https://oficina.aditumconsulting.com/herramientas/firmas`
- Tarjeta, gafete y pantalla: `https://oficina.aditumconsulting.com/herramientas/tarjetas`

El código y su documentación viven ahora en el repo del panel
(`web/public/herramientas/estatico/` y `docs/herramientas/`). Las firmas
nuevas cargan su logo desde `https://oficina.aditumconsulting.com/firma/v2/logo.png`.

## Por qué este repo sigue encendido

Cada firma de correo copiada antes de la mudanza lleva horneada una URL de
GitHub Pages para su logo (y, las más viejas, para sus iconos). Este repo
existe para que esas URLs sigan respondiendo:

| Firmas generadas | Apuntan a | Aquí |
|---|---|---|
| Antes del 15 jun 2026 (app en la raíz) | `aditum-consulting.github.io/firmas/assets/{logo,icon-*}.png` | `assets/` |
| 15 jun – dic 2026 | `aditum-consulting.github.io/firmas/firmas/assets/{logo,icon-*}.png` | `firmas/assets/` |

`assets/` se restauró en diciembre de 2026: la reestructura de junio lo
había movido a `firmas/assets/` y las firmas más viejas mostraban el logo roto.

## Reglas

- **No** privatizar, renombrar ni transferir el repo o la organización, y
  **no** apagar GitHub Pages: rompería a la vez todas las firmas viejas.
- **No** mover, renombrar ni borrar nada en `assets/` ni en `firmas/assets/`.
- No agregar código nuevo aquí: va en el panel.

Las páginas `index.html` que quedan solo redirigen a la Oficina.
