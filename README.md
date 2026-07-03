# Pick&Pack TR

Prototipo funcional de una app para el flujo de **surtido, empaque, envío y facturación**
de Grupo Refaccionario TR, construida como una sola página HTML (sin backend).

## Flujo que cubre

1. **Asesores** — cargan la cotización en PDF; la app detecta cliente, asesor, folio,
   términos de pago, SKU y cantidades automáticamente.
2. **Almacén** — surte los productos y confirma.
3. **Embarques** — verifica la mercancía, empaca, captura la guía y registra el envío.
   Si falta algo, regresa el pedido a Almacén (solo el código faltante, sin duplicar trabajo).
4. **Facturación** — agrega número de factura y costo de envío para cerrar el pedido.
5. **Pantalla** — vista tipo monitor para dejar puesta en el almacén, con prioridad
   automática para pedidos de Mostrador y Local, y alertas de faltantes.
6. **Historial** — bitácora completa, exportable a Excel.

## ⚠️ Importante sobre el almacenamiento de datos

Esta app se construyó originalmente para correr dentro de **Claude** (Anthropic), donde
usa una función llamada `window.storage` para compartir los datos en tiempo real entre
todas las personas que abren el mismo enlace.

Si abres este archivo **fuera de Claude** (por ejemplo, publicado aquí en GitHub Pages),
esa función no existe, así que la app usa automáticamente un respaldo con
`localStorage` del navegador. Esto significa:

- ✅ La app funciona normalmente y guarda tus datos.
- ⚠️ Los datos **solo se guardan en ese navegador/dispositivo** — no se comparten en
  tiempo real entre distintas personas o dispositivos como sí pasa dentro de Claude.

Para trabajo en equipo real (varias personas, varios dispositivos, viendo la misma
información al mismo tiempo) hace falta conectar un backend compartido — por ejemplo
Firebase, Supabase, o el propio Odoo de la empresa. Ese es el siguiente paso natural
de este proyecto.

## Cómo verlo

- **Localmente:** abre `index.html` directamente en tu navegador.
- **Publicado en la web:** activa GitHub Pages en este repositorio (Settings → Pages →
  Branch: `main` → carpeta `/root`) y se publicará en
  `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Tecnologías

- HTML + CSS + JavaScript puro (sin frameworks, sin build).
- [pdf.js](https://mozilla.github.io/pdf.js/) para leer las cotizaciones en PDF.
- [SheetJS (xlsx)](https://sheetjs.com/) para exportar reportes a Excel.
