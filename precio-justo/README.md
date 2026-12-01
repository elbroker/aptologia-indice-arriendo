# Precio justo: venta por m² por barrio

**English:** Fair-price reference: asking sale price per m² by neighborhood in Colombia

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/cuanto-cobrar-de-arriendo](https://www.aptologia.com/cuanto-cobrar-de-arriendo)**

## Descripción (ES)
Precio de venta por m² (cuartiles y mediana) por barrio, tipo de inmueble, habitaciones y estrato: la base de la calculadora de precio justo. Cobertura: ciudad, barrio. Fuente: Avisos recopilados por Aptología.

- Cobertura geográfica: Colombia
- Cobertura temporal / corte: 2026-11-13
- Archivos: 43 CSV (13,298 filas en total)
- Variables: `ciudad`, `barrio`, `tipo`, `habitaciones`, `estrato`, `venta_m2_p25`, `venta_m2_mediana`, `venta_m2_p75`, `avisos`

## Description (EN)
Fair-price reference: asking sale price per m² by neighborhood in Colombia. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/cuanto-cobrar-de-arriendo

## Metodología / Methodology
- Avisos de arriendo y venta recorridos cada noche en los principales portales e inmobiliarias de Colombia; un mismo inmueble publicado varias veces cuenta una sola vez (dirección, área, precio y huella de fotos).
- Es **precio pedido**, no precio firmado; el arriendo se toma sin administración cuando el aviso la separa. Se descartan precios o áreas imposibles.
- Se usa la **mediana**, no el promedio. Cada cifra trae `n`. Un lugar solo aparece con datos suficientes (15+ avisos por barrio; mínimos declarados en el catastro).
- Catastro: UAECD (Bogotá), IGAC (catastro multipropósito) y catastros de Medellín, Cartagena, Bucaramanga, Pereira y Floridablanca. Nunca se publican datos de un predio o propietario: solo agregados.
- No mide el precio final negociado, los inmuebles sin aviso en internet ni el estado de cada inmueble.
- Metodología completa: https://www.aptologia.com/datos/metodologia

## Archivos y fuente exacta / Files and exact source
| Archivo | URL de origen en aptologia.com | Nota de la fuente |
|---|---|---|
| `data/medellin.csv` | https://www.aptologia.com/datos/csv/precio-justo/medellin | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/bogota.csv` | https://www.aptologia.com/datos/csv/precio-justo/bogota | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/envigado.csv` | https://www.aptologia.com/datos/csv/precio-justo/envigado | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/barranquilla.csv` | https://www.aptologia.com/datos/csv/precio-justo/barranquilla | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/rionegro.csv` | https://www.aptologia.com/datos/csv/precio-justo/rionegro | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/cali.csv` | https://www.aptologia.com/datos/csv/precio-justo/cali | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/sabaneta.csv` | https://www.aptologia.com/datos/csv/precio-justo/sabaneta | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/pereira.csv` | https://www.aptologia.com/datos/csv/precio-justo/pereira | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/cartagena.csv` | https://www.aptologia.com/datos/csv/precio-justo/cartagena | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/bello.csv` | https://www.aptologia.com/datos/csv/precio-justo/bello | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/chia.csv` | https://www.aptologia.com/datos/csv/precio-justo/chia | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/santa-marta.csv` | https://www.aptologia.com/datos/csv/precio-justo/santa-marta | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/bucaramanga.csv` | https://www.aptologia.com/datos/csv/precio-justo/bucaramanga | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/itagui.csv` | https://www.aptologia.com/datos/csv/precio-justo/itagui | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/cucuta.csv` | https://www.aptologia.com/datos/csv/precio-justo/cucuta | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/cajica.csv` | https://www.aptologia.com/datos/csv/precio-justo/cajica | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/armenia.csv` | https://www.aptologia.com/datos/csv/precio-justo/armenia | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/manizales.csv` | https://www.aptologia.com/datos/csv/precio-justo/manizales | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/el-retiro.csv` | https://www.aptologia.com/datos/csv/precio-justo/el-retiro | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/la-estrella.csv` | https://www.aptologia.com/datos/csv/precio-justo/la-estrella | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/floridablanca.csv` | https://www.aptologia.com/datos/csv/precio-justo/floridablanca | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/jamundi.csv` | https://www.aptologia.com/datos/csv/precio-justo/jamundi | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/zipaquira.csv` | https://www.aptologia.com/datos/csv/precio-justo/zipaquira | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/soacha.csv` | https://www.aptologia.com/datos/csv/precio-justo/soacha | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/ibague.csv` | https://www.aptologia.com/datos/csv/precio-justo/ibague | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/madrid.csv` | https://www.aptologia.com/datos/csv/precio-justo/madrid | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/la-ceja.csv` | https://www.aptologia.com/datos/csv/precio-justo/la-ceja | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/dosquebradas.csv` | https://www.aptologia.com/datos/csv/precio-justo/dosquebradas | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/puerto-colombia.csv` | https://www.aptologia.com/datos/csv/precio-justo/puerto-colombia | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/la-calera.csv` | https://www.aptologia.com/datos/csv/precio-justo/la-calera | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/marinilla.csv` | https://www.aptologia.com/datos/csv/precio-justo/marinilla | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/monteria.csv` | https://www.aptologia.com/datos/csv/precio-justo/monteria | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/palmira.csv` | https://www.aptologia.com/datos/csv/precio-justo/palmira | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/mosquera.csv` | https://www.aptologia.com/datos/csv/precio-justo/mosquera | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/el-carmen-de-viboral.csv` | https://www.aptologia.com/datos/csv/precio-justo/el-carmen-de-viboral | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/piedecuesta.csv` | https://www.aptologia.com/datos/csv/precio-justo/piedecuesta | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/neiva.csv` | https://www.aptologia.com/datos/csv/precio-justo/neiva | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/yumbo.csv` | https://www.aptologia.com/datos/csv/precio-justo/yumbo | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/girardot.csv` | https://www.aptologia.com/datos/csv/precio-justo/girardot | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/tocancipa.csv` | https://www.aptologia.com/datos/csv/precio-justo/tocancipa | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/copacabana.csv` | https://www.aptologia.com/datos/csv/precio-justo/copacabana | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/villavicencio.csv` | https://www.aptologia.com/datos/csv/precio-justo/villavicencio | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |
| `data/sopo.csv` | https://www.aptologia.com/datos/csv/precio-justo/sopo | Fuente: Aptologia (https://www.aptologia.com/cuanto-cobrar-de-arriendo). © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-13. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/cuanto-cobrar-de-arriendo.

## Cita sugerida / Suggested citation
Aptología (2026). Precio justo: venta por m² por barrio [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/cuanto-cobrar-de-arriendo. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/cuanto-cobrar-de-arriendo
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com
