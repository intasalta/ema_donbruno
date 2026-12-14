# Estación Meteorológica Automática — Don Bruno (Grupo Lucci)

Proyecto independiente listo para publicar en GitHub Pages con actualización automática desde **WeatherLink v2 API**.

- **Estación:** Don Bruno (`GL06 Don Bruno`)
- **Ubicación:** Lote 5 de Weisburg, Anta, Salta (`-25.23216`, `-63.32219`, Altitud `275 msnm`)
- **Station ID (WeatherLink v2):** `157630`
- **Modelo / Gateway:** Davis Vantage Pro2 (WeatherLink Live)
- **Enlace WeatherLink:** https://www.weatherlink.com/browse/30bf3a55-588e-4025-93a5-c54d95f9b565

## Archivos generados automáticamente

- `current.json`: Condiciones actuales + extremos diarios, mensuales y anuales.
- `downld02.txt` / `.csv` / `.xlsx`: Reporte de las últimas 48 horas.
- `downld08.txt` / `.csv` / `.xlsx`: Reporte de los últimos 8 días.
- `datos_diarios.json` / `datos_diarios.csv`: Acumulado diario histórico persistente en GitHub.
- `NOAAMO.TXT` y `NOAAYR.TXT`: Resúmenes mensuales y anuales en formato oficial NOAA.
- `YYYY_MM.pdf` e `informes.json`: Informes climatológicos mensuales en PDF generados automáticamente al cierre de cada mes.
- `index.html`, `resumen.html`, `tiempo_hoy.html`: Tablero principal, resumen mensual/anual e interfaz móvil PWA.

## Configuración en GitHub

1. Crear un repositorio en GitHub y subir el contenido completo de esta carpeta.
2. En **Settings → Secrets and variables → Actions**, agregar dos *Repository secrets*:
   - `WEATHERLINK_API_KEY`
   - `WEATHERLINK_API_SECRET`
3. En **Settings → Pages**, habilitar **Deploy from a branch** (`main` / `root`).
4. El workflow `.github/workflows/actualizar_clima.yml` actualizará los datos cada 30 minutos automáticamente.

## Ejecución local / Backfill histórico

Copiar `.env.example` a `.env` con tus claves de WeatherLink v2 y ejecutar:

```bash
pip install pandas openpyxl reportlab
python actualizar_clima.py
# Para descargar todo el año 2026 desde WeatherLink v2:
python backfill_anio.py --start 2026-01-01
```
