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

-   `python3 process_data.py`: Hace procesamiento del texto de reclamo y extrae features. La salida es un archivo .csv

### Predicción de daño

-   `python3 model.py`: Contiene la formula utilizada para el modelo de predicción de daño. La salida es un archivo .csv
    con el formato adecuado para subirlo a Kaggle

## Licencia

[MIT](LICENSE)
