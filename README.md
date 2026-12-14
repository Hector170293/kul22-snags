# KUL22 Snags · Hub de campo

App web para levantar snags en obra desde iPhone, iPad o laptop, **con o sin conexión**.

- Se instala desde Safari: Compartir → *Añadir a pantalla de inicio*.
- Funciona sin internet una vez instalada (service worker `sw.js`).
- Planos PDF, snags y fotos se guardan **solo en el equipo** (IndexedDB). Este repositorio no contiene planos ni datos de proyecto.
- *Sincronizar* genera un paquete de cambios (`.json` con fotos) que se guarda en OneDrive y se une al registro principal.
- Los datos de ejemplo del panel y de los informes son ficticios.

Archivos: `index.html` (app completa, incluye pdf.js, jsPDF y ExcelJS), `sw.js`, `manifest.webmanifest`, iconos.
