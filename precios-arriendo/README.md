# Precios del arriendo por barrio

**English:** Rent prices by neighborhood in Bogotá, Medellín, Cali and Barranquilla

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/precios-de-arriendo/bogota](https://www.aptologia.com/precios-de-arriendo/bogota)**

## Descripción (ES)
Arriendo mediano pedido y cuartiles por barrio, con cantidad de avisos, medido cada noche. Cobertura: ciudad, barrio. Fuente: Avisos recopilados por Aptología.

- Cobertura geográfica: Bogotá (y cada ciudad en su propia URL), Colombia
- Cobertura temporal / corte: 2026-08-04/2026-11-22
- Archivos: 4 CSV (851 filas en total)
- Variables: `barrio`, `avisos`, `mediana`, `p25`, `p75`

## Description (EN)
Rent prices by neighborhood in Bogotá, Medellín, Cali and Barranquilla. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/precios-de-arriendo/bogota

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
| `data/bogota.csv` | https://www.aptologia.com/precios-de-arriendo/bogota/datos.csv | Precios de arriendo de apartamentos en Bogotá, por barrio Fuente: Aptologia — https://www.aptologia.com/precios-de-arriendo/bogota Fecha de los datos: 2026-11-07 Medido sobre apartamentos en arriendo publicados en 26 portales e inmobiliarias. Es precio PEDIDO, no pactado. No incluye administracion. Excluye casas y habitaciones. Solo barrios con 15 avisos o mas. © Aptologia. Si usas estos datos, cita a Aptologia con enlace. |
| `data/medellin.csv` | https://www.aptologia.com/precios-de-arriendo/medellin/datos.csv | Precios de arriendo de apartamentos en Medellín, por barrio Fuente: Aptologia — https://www.aptologia.com/precios-de-arriendo/medellin Fecha de los datos: 2026-11-07 Medido sobre apartamentos en arriendo publicados en 26 portales e inmobiliarias. Es precio PEDIDO, no pactado. No incluye administracion. Excluye casas y habitaciones. Solo barrios con 15 avisos o mas. © Aptologia. Si usas estos datos, cita a Aptologia con enlace. |
| `data/cali.csv` | https://www.aptologia.com/precios-de-arriendo/cali/datos.csv | Precios de arriendo de apartamentos en Cali, por barrio Fuente: Aptologia — https://www.aptologia.com/precios-de-arriendo/cali Fecha de los datos: 2026-11-07 Medido sobre apartamentos en arriendo publicados en 26 portales e inmobiliarias. Es precio PEDIDO, no pactado. No incluye administracion. Excluye casas y habitaciones. Solo barrios con 15 avisos o mas. © Aptologia. Si usas estos datos, cita a Aptologia con enlace. |
| `data/barranquilla.csv` | https://www.aptologia.com/precios-de-arriendo/barranquilla/datos.csv | Precios de arriendo de apartamentos en Barranquilla, por barrio Fuente: Aptologia — https://www.aptologia.com/precios-de-arriendo/barranquilla Fecha de los datos: 2026-11-07 Medido sobre apartamentos en arriendo publicados en 26 portales e inmobiliarias. Es precio PEDIDO, no pactado. No incluye administracion. Excluye casas y habitaciones. Solo barrios con 15 avisos o mas. © Aptologia. Si usas estos datos, cita a Aptologia con enlace. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/precios-de-arriendo/bogota.

## Cita sugerida / Suggested citation
Aptología (2026). Precios del arriendo por barrio [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/precios-de-arriendo/bogota. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/precios-de-arriendo/bogota
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com
