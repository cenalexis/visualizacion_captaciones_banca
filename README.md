# Captaciones de la Banca Privada en Ecuador por Provincia (Dic. 2025)

Análisis territorial y visualización en Python de las captaciones del sistema bancario privado ecuatoriano al cierre de diciembre de 2025 ($60.12 mil millones), a partir de los boletines estadísticos de la Superintendencia de Bancos.

## Resultados

| 01 / 04 · Captaciones totales | 02 / 04 · Ahorros en Sierra |
| :---: | :---: |
| ![Captaciones totales](sq_slide1_totales.png) | ![Duelo de ahorros Sierra](sq_slide2_ahorros_sierra.png) |
| **03 / 04 · Ahorros en Costa, Amazonía e Insular** | **04 / 04 · Pólizas a plazo >1 año** |
| ![Duelo de ahorros Costa y Amazonía](sq_slide3_ahorros_costa_amazonia.png) | ![Pólizas mayores a 361 días](sq_slide4_plazo_361.png) |

## Estructura del repositorio

- `query.ipynb`: limpieza y transformación de la base cruda mensual de la Superintendencia de Bancos (`CAPTACIONES BANCA PRIVADA 2025_12.xlsx`) desde formato matricial a tabla estructurada (`resultado_query.xlsx`).
- `mapa.ipynb`: filtrado al corte de diciembre de 2025, cálculo de cuotas y rankings provinciales por tipo de depósito, preparación cartográfica con `geopandas` y `shapely` (`polylabel`), y generación de las cuatro láminas en formato `1:1`.
- `estilo_bancos.json` y `logos/`: paleta hexadecimal e isotipos de las entidades bancarias.
- `gadm41_ECU_1.*`: cartografía provincial de Ecuador (GADM 4.1).

## Reproducción

```bash
pip install -r requirements.txt
```

Ejecutar `query.ipynb` (opcional si ya se cuenta con `resultado_query.xlsx`) y posteriormente `mapa.ipynb`.

---
Fuente de datos: Superintendencia de Bancos del Ecuador (corte diciembre 2025).  
Visualización: **@datoma.ec**
