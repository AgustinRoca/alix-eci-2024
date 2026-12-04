# Competencia AlixPartners ECI 2024

## SierraVolt Energética Limitada: Estimación de daño en patrimonio producido por incendios

Solución para la competencia de datos de AlixPartners en la ECI 2024 (julio de 2024): estimar el daño a propiedades
causado por un incendio forestal en Córdoba, a partir de los reclamos de los propietarios y de imágenes satelitales.
El proyecto está terminado y no se mantiene.

### Instalación

Requiere Python 3.12.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

La carpeta `data/` ya trae el archivo de reclamos de la competencia y las salidas intermedias, así que `model.py` se
puede correr directamente. Para regenerar `clean_raw_data.csv` hacen falta los shapefiles de parcelas en
`data/parcelas_sanroque.*` y `data/parcelas_santiago.*`, y los TIFF en `satimgs/dnbr.tif`, `satimgs/sep/ndvi.tif` y
`satimgs/nov/ndvi.tif`. Estos archivos no están en el repositorio.

### Preprocesamiento

#### Archivos necesarios

- Claims-WorkingFile_v2.csv
- .dbf, .prj, .shp, .shx de las parcelas de San Roque y Santiago
- Imagenes TIFF mostrando DNBR y NDVI que incluyan las zonas de San Roque y Santiago (Calculadas utilizando QGIS)

#### Scripts

-   `python3 clean_raw_data.py`: Matchea los datos de Claims-WorkingFile_v2.csv con los archivos .shp de las parcelas de
 San Roque y Santiago. También incluye el DNBR y NDVI promedio de cada parcela. La salida es un archivo .csv

-   `python3 process_data.py`: Hace procesamiento del texto de reclamo y extrae features. La salida es un archivo .csv.
    Las features de texto se exploraron pero el modelo final no las usa.

### Predicción de daño

-   `python3 model.py`: Contiene la formula utilizada para el modelo de predicción de daño. La salida es un archivo .csv
    con el formato adecuado para subirlo a Kaggle

### Cómo funciona el modelo

El modelo final es una fórmula ajustada a mano contra la tabla de posiciones. Usa solo cuatro columnas: la valuación
fiscal de la parcela, el monto reclamado, el dNBR medio de la parcela y el daño ya validado.

- Si la parcela ya tiene el daño validado en el archivo de reclamos (7 de las 1.047 del test), devuelve ese valor.
- Si el reclamo supera 10 veces la valuación fiscal, predice una fracción de la valuación según cuán quemada está la
  parcela: 0,9 si el dNBR es mayor a 0,1; 0,81 si es mayor a 0; 0,54 si es mayor a -0,1; y 0,27 en el resto.
- Si no, predice `0,45 × valuación² / reclamo`.
- Las parcelas sin datos de parcela (2) quedan en 0.

Los reclamos y el test se cruzan con las parcelas por el número de parcela, sin la localidad: en el archivo de reclamos
418 de los 1.047 ids tienen la localidad equivocada (`test.csv` coincide con los shapefiles), y ningún número se repite
entre San Roque y Santiago.

`data/clean_raw_data.csv` se generó antes de corregir el cálculo de mínimos y máximos en `parcels.py`, así que sus
columnas `*_min` y `*_max` cuentan como 0 los píxeles de alrededor de la parcela. El modelo no las usa, y para
regenerarlas hacen falta los shapefiles y TIFF que no están en el repositorio.

## Licencia

[MIT](LICENSE)
