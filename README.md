# REC · Lista de precios

Web estática (sin build) con la lista de precios **mayorista** de bases (Bronce, Plata, Oro). No publica precios minoristas. Precios reales cargados el 25/10/2026 desde "Lista de precios REC" (los mismos del cotizador).

- `index.html`: la página.
- `data/config.json`: textos, formas, niveles y contacto (WhatsApp, tienda, Instagram). Se edita a mano. En `pdf.fotos` van las 4 fotos de diseños del PDF (URLs de Tiendanube).
- Link para mandar a mayoristas: `https://paulozzt.github.io/rec-lista-precios/#lista` (cae justo en la tabla de precios).
- Botón "Descargar lista en PDF": arma en el navegador una hoja A4 con todos los precios, fotos de diseños y datos de contacto. Usa `assets/vendor/jspdf.umd.min.js` (jsPDF 2.5.2) y `assets/fonts/` (Montserrat).
- `data/precios.json`: precio por base de cada nivel mayorista, por medida. Lo genera el cronjob.
- `scripts/actualizar_precios.py` + `.github/workflows/actualizar-precios.yml`: todos los lunes baja la hoja "LISTA WEB" publicada como CSV y reescribe `precios.json`.

## Conectar con la planilla

1. Crear un Google Sheet aparte ("REC · Lista web"). **Nunca publicar la planilla de producción.**
2. En A1: `=QUERY(IMPORTRANGE("<link planilla producción>";"LISTAS!A:F");"select Col1, Col2, Col4, Col5, Col6 where Col2 is not null";1)` y dar "Permitir acceso".
3. Archivo → Compartir → Publicar en la web → esa hoja → CSV. Copiar el link.
4. En GitHub: Settings → Secrets → Actions → `SHEET_CSV_URL` = ese link.
5. Actions → "Actualizar precios" → Run workflow (para probar sin esperar al lunes).

## Probar local

Servir la carpeta (por ejemplo `python -m http.server`) y abrir `index.html`.
