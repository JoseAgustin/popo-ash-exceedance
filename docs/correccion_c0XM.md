# Simulaciones desfasadas en los c0XM (abril de 2018 y 2020): corrección aplicada el 2026-11-27

**Estado: aplicada.** Los cinco archivos afectados (`c03M-2018`, `c05M-2018`, `c10M-2018`, `c05M-2020`, `c10M-2020`) se sustituyeron el 2026-11-27 por versiones corregidas (reemplazo atómico, sha256 antes y después en `reemplazo_MANIFEST.txt`, respaldo de los originales con sha256). `outputs/example/` se regeneró con los datos corregidos.

## Nota sobre la versión de Fall3D

La serie 2018-2023 es Fall3D 7.2 (el atributo TITLE de los c0XM lo confirma), pero el censo del 1 de diciembre de 2026 (atributo `TITLE` de las 157 752 salidas `.res.nc` de 2018-2023) encontró que **5 217 de 157 752 salidas (3.3 %)** (3 escenarios × 52 584 h) se regeneraron con Fall3D 7.1 en abril de 2024. Por año: 2018: 3 903 (abril completo y 1 414 de agosto), 2019: 81, 2020: 8, 2021: 357, 2022: 173, 2023: 695 (298 en junio). De una muestra de 48, 40 son idénticas bit a bit con los c0XM; las otras 8 son los registros de 2020 ya reemplazados. Solo los 5 c0XM reemplazados el 27 de noviembre de 2026 difieren de los .res.nc actuales. Las 3 903 horas 7.1 de 2018 (suma de los 3 escenarios, según `horas_7.1.csv`) se reparten así: abril 2 160 (720 por escenario), agosto 1 414 y 329 en los otros siete meses (mayo 13, junio 41, julio 36, septiembre 35, octubre 109, noviembre 40, diciembre 55). Lista hora por hora (horas_7.1.csv) disponible bajo petición al autor.

Los 5 c0XM reemplazados el 2026-11-27 son los únicos que difieren de los .res.nc actuales. El código no cambia: la detección lee `TITLE` del c0XM (7.2) y el censo solo se documenta, en la columna `nota` de `file_inventory.csv` (claves `replaced_files` y `replaced_note` de `config/config.yml`), en la nota del periodo 2018-2023 (`combo_note`) y en el atributo global `nota_reemplazo` de `prob_exceedance.nc` (transliterado a ASCII, porque el NetCDF clásico no admite acentos en atributos).

La tabla siguiente cuenta solo las horas de los c0XM reemplazados el 2026-11-27 (abril de 2018 y 8 registros de 2020). No es el total de horas con 7.1: el censo del 1-dic-2026 encontró 5 217 de 157 752 salidas (3.3 %) con título 7.1 en 2018-2023, y en las demás una muestra de 48 coincide bit a bit con los c0XM.

Horas reemplazadas (7.1) y fracción de las 52 584 horas de 2018-2023:

| Escenario | Abril 2018 | Registros 2020 | Total reemplazado | Fracción de 2018-2023 |
|---|---|---|---|---|
| 3 km (c03M) | 720 | 0 | 720 | 1.37 % |
| 5 km (c05M) | 720 | 3 | 723 | 1.38 % |
| 10 km (c10M) | 720 | 5 | 725 | 1.38 % |

### Archivos con HH 25-36
Además de los 24 archivos diarios habituales (HH 01-24), en las salidas de 2017, 2018 y 2019 hay archivos `p_HHh_CCM.res.nc` con HH de 25 a 36. Son pronósticos de ceniza de la hora 25 a la 36, porque se deseaba contar con 36 horas de pronóstico. Cada archivo, sea HH 01-24 o HH 25-36, es una simulación de 8 h con 1 h de erupción que comienza en la hora 11 + HH contada desde las 00 UTC del directorio (`RUN_START` = 11 + HH h; las cabeceras leídas son compatibles con esto). Para HH 25-36 el inicio cae al día siguiente (12:00 a 23:00 UTC). El inicio de un HH 30 del día D coincide con el de un HH 06 del día D+1, pero el depósito final no es idéntico (correlación de 0.70 a 0.89 en tres parejas): son simulaciones distintas. Suman 8 996 archivos en 2017, 3 219 en 2018 (ene-jun y oct-dic) y 1 767 en ene-feb de 2019 (3 escenarios). Hasta el 18-abr-2018 llegan a HH 36; desde el 19-abr-2018 solo hay HH 25. Los c0XM (`crea_IA.sh`, línea 32), HazardMaps (`hazard_maps.sh`, línea 20) y el censo de versión solo leen HH 01-24, así que el fechado y los denominadores de este repositorio no cambian. En una muestra de 2017 (66 archivos HH 25-36 y 33 de control HH 01-24, en 33 días de 11 meses; octubre no tiene extras), ambos tipos pasan de Fall3D 7.1 a 7.2 el mismo día: el último día con 7.1 es el 4 de julio de 2017 y el primero con 7.2 es el 5 de julio de 2017. Es una muestra, no un censo (el título se leyó con `grep` sobre la cabecera), y esa fecha no coincide con el cronograma de cambio de versión documentado antes. En muestras de 30 + 30 archivos (abril de 2018 y ene-feb de 2019) los 60 son Fall3D 7.2. La anomalía de 2 tiempos de `p_30h_03M` en abril de 2018 (17 de 17 días) no aparece en 2017 (10 tiempos en tres días); sigue sin comprobarse si los demás extras de abril de 2018 están truncados.

## Hallazgo

Al comparar el acumulado anual de este repositorio con HazardMaps (mismas simulaciones `p_HHh_CCM.res.nc`, umbral 0.1 kg/m², último paso de cada pronóstico) los conteos por celda coinciden en todos los meses salvo en los siguientes. Las diferencias no vienen del umbral ni del denominador: algunos `.res.nc` se regeneraron **después** de armar los `c0XM` y los registros de los `c0XM` conservaban la versión anterior.

| Archivo c0XM | Registros que difieren | Detalle |
|---|---|---|
| `c03M-2018`, `c05M-2018`, `c10M-2018` | 708, 707 y 706 de 720 en abril de 2018 | Los `.res.nc` de abril de 2018 se regeneraron después de construir el c0XM. Solo coinciden 12-14 registros por caso (las horas 14-24 del 1 de abril y 1-3 más). |
| `c05M-2020` | 3 (2020-08-11 01 h, 2020-10-18 02 h, 2020-11-03 11 h) | `.res.nc` regenerados después de construir el c0XM. |
| `c10M-2020` | 5 (2020-02-03 18 h, 02-06 11 h, 08-03 15 h, 08-07 03 h, 08-15 21 h) | Los registros del c0XM tenían un `LOAD` máximo de ~2e-4 kg/m2; los `.res.nc` actuales dan 0.5-3.4 kg/m2. |

En el resto de 2018-2023 no se encontraron diferencias: se compararon bit a bit los 3 850 `.res.nc` con fecha de modificación posterior a la construcción del `c0XM` (menos 24 h) y 720 simulaciones de control al azar (40 por año y caso); todas las demás coinciden. Dos celdas en 10M 2019 (febrero y junio) difieren solo porque HazardMaps usa `>=` y este repositorio `>`: el valor es exactamente float32(0.1).

**Diferencias entre las dos corridas de abril de 2018.** Los `.res.nc` actuales (título Fall3d 7.1) tienen en abril de 2018 una masa depositada de 0.35-0.48 veces la de los `c0XM` anteriores (mediana por simulación, según el caso); la correlación espacial mediana del campo diario medio es 0.89 en 3 km y 0.77 en 10 km. El autor eligió la reconstrucción desde los `.res.nc` actuales (la misma que usó HazardMaps para el artículo).

## Procedimiento

`scripts/corrige_registros_c0XM.py` copia el original a un archivo nuevo (los `.res.nc` leídos del servidor en solo lectura) y sustituye solo los registros indicados por el `LOAD` del último paso de `time` del `.res.nc` (equivale a `ncks -d time,-1 -v LOAD,lat,lon`), con el registro `i = AAAA-01-01 00:00 + i horas`. No cambia atributos, formato (NetCDF3 de 64 bits), dimensiones ni otras variables, y verifica bit a bit el resultado.

```
python scripts/corrige_registros_c0XM.py --original c03M-2018.nc --reemplazos rep_c03M-2018.npz --salida c03M-2018.corregido.nc
```

## Efecto sobre los resultados (corrida con el mismo código, 18 archivos 2018-2023 y 6 v8)

Con los `c0XM` corregidos, `prob_exc_year` coincide con HazardMaps con diferencia 0 en 2018-2022, salvo las 2 celdas de 10M 2019. Frente a los valores actuales de `outputs/` (que la corrida de referencia reproduce byte a byte):

| Magnitud | 2018 | 2018-2023 | 2018-2025 |
|---|---|---|---|
| P máxima, 3 km (%) | 16.735 → 16.632 | 16.729 → 16.726 | 15.687 → 15.674 |
| P máxima, 5 km (%) | 17.603 → 17.591 | 17.117 → 17.112 | sin cambio |
| P máxima, 10 km (%) | 15.833 → 15.799 | 14.449 → 14.503 | 13.785 → 13.773 |
| Cambio máximo del área por nivel de probabilidad | -7.7 % (3 km, 5 %) | -1.3 % | -1.4 % |
| Horas con excedencia (3 km / 10 km) | -3 / sin cambio | -3 / +5 | -3 / +5 |

La posición de la probabilidad máxima no cambia, salvo en 10M 2018, donde la longitud pasa de -97.711 a -97.630 (un nodo de la rejilla). Los periodos y las conclusiones no cambian.

## Pasos realizados
1. Decisión del usuario (opción A): sustituir los cinco archivos.
2. Respaldo de los originales (sha256) y reemplazo atómico por archivo (copia temporal, verificación, `mv`).
3. Reejecución de `python/exceedance.py` y `R/run_all.R` (NetCDF idénticos, tablas dentro de 1e-6), test sintético y regeneración de `outputs/example/`.
4. Los cambios en tablas y figuras de `outputs/example/` respecto al repositorio publicado se describen en el historial de git.

## Pendientes (no realizados; decide el usuario)
- **Efecto de 7.1 frente a 7.2:** el autor indicó que el cálculo de Fall3D no cambia entre ambas versiones, pero una comparación del código (11-dic-2026) no lo confirma; el efecto sobre el depósito no está medido (ver «Efecto de la versión» en `docs/datos.md`). El desglose mensual de las horas 7.1 de 2018 está en la nota de versión.
- **Salidas regeneradas con la nota del censo (2026-12):** `file_inventory.csv`, `max_probability.csv`, `summary_scenario_period.csv` y `area_by_probability_level.csv` de `outputs/example/` se regeneraron solo para actualizar el texto de nota; los valores numéricos son idénticos (tolerancia 1e-6).
