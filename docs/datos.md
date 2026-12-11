# Datos de entrada

Archivos `cXXM-AAAA.nc`, uno por escenario y año, con el depósito de ceniza en suelo del último paso de tiempo de cada pronóstico horario de FALL3D. Los arma `crea_IA.sh` (NCO) a partir de las salidas `p_<HH>h_<CASO>.res.nc` de cada día.

| Escenario | Altura de columna sobre el cráter |
|-----------|-----------------------------------|
| c03M | 3 km |
| c05M | 5 km |
| c10M | 10 km |

El patrón de nombre es `file_pattern: "{scenario}-{year}.nc"` (config). Copias como `c03M-2024.nc.prev_20240424` (versión 7.2 anterior e incompleta de 2024) no coinciden con el patrón y se ignoran. Los años de `years` cuyo archivo no existe se omiten con un aviso.

## Fall3D 7.2 (2018-2023, con 3.3 % de las salidas calculadas con 7.1) y Fall3D v8 (2024-2025)

| | 2018-2023 | 2024 y 2025 |
|---|---|---|
| Fall3D | 7.2 (5 217 de 157 752 salidas, 3.3 %, calculadas con 7.1) | 8 (8.0.1 y 8.2.1) |
| Variable en `c*-AAAA.nc` | `LOAD` | `LOAD` (crea_IA.sh 2.0 lee `tephra_grn_load` y la renombra); se acepta también `tephra_grn_load` |
| Rejilla | 100 × 100 (~0,0404°, ~4,5 km) | 101 × 101 (0,04°) |
| Dominio | lon −100,62 a −96,62; lat 17,02 a 21,02 | el mismo |
| `horas` | escalar igual a 0 (crea_IA.sh 1.0) | un valor por registro: horas desde `AAAA-01-01 00:00` |
| Identificación | atributo global `TITLE = "Fall3d 7.2 results"` (5 217 de 157 752 `.res.nc` dicen `Fall3d 7.1 results`, pero el c0XM conserva su atributo `TITLE` = 7.2: los archivos corregidos mantienen los atributos globales del original) | atributo `source = "FALL3D model version 8.0.1"` o `Code_version = "8.2.1"` |

Común a ambas versiones: `LOAD(hora, time, lat, lon)` en kg/m2, `time` de tamaño 1, `hora` como dimensión de registro. Cráter: 19,023 N, −98,622 E.

### Fall3D 7.1 en 2018-2023 (censo del 1-dic-2026)
La serie 2018-2023 es Fall3D 7.2 (el atributo TITLE de los c0XM lo confirma), pero el censo del 1 de diciembre de 2026 (atributo `TITLE` de las 157 752 salidas `.res.nc` de 2018-2023) encontró que **5 217 de 157 752 salidas (3.3 %)** (3 escenarios × 52 584 h) se regeneraron con Fall3D 7.1 en abril de 2024. Por año: 2018: 3 903 (abril completo y 1 414 de agosto), 2019: 81, 2020: 8, 2021: 357, 2022: 173, 2023: 695 (298 en junio). De una muestra de 48, 40 son idénticas bit a bit con los c0XM; las otras 8 son los registros de 2020 ya reemplazados. Solo los 5 c0XM reemplazados el 27 de noviembre de 2026 difieren de los .res.nc actuales. Las 3 903 horas 7.1 de 2018 (suma de los 3 escenarios, según `horas_7.1.csv`) se reparten así: abril 2 160 (720 por escenario), agosto 1 414 y 329 en los otros siete meses (mayo 13, junio 41, julio 36, septiembre 35, octubre 109, noviembre 40, diciembre 55). Lista hora por hora (horas_7.1.csv) disponible bajo petición al autor.

**Efecto de la versión.** El autor indicó que el cálculo de Fall3D no cambia entre las versiones 7.1 y 7.2; una comparación del código (11-dic-2026) no lo confirma. En el modelo de velocidad de caída de Ganser, que usa este sistema según el autor, 7.2 cambia el factor de forma rk1 y el criterio de convergencia; en un cálculo ilustrativo la velocidad de caída difiere entre 0 y -1.8 %. También cambia la corrección de pendiente del terreno (corvver.f90), que ya no se resta a la velocidad de caída de las partículas, y se corrige el depósito con la opción de reinicio. No se compiló ni ejecutó ningún modelo: el efecto sobre el depósito no está medido, y año y versión están confundidos en los datos. El título de las salidas distingue las versiones porque el autor lo modificó al compilar 7.2 (el código original de 7.2 escribe «Fall3d 7.1 results»). La página del INGV solo da las fechas de lanzamiento (7.1 en febrero y 7.2 en junio de 2017).

Los cinco archivos reemplazados (`c03M-2018`, `c05M-2018`, `c10M-2018`, `c05M-2020`, `c10M-2020`) se documentan en la columna `nota` de `file_inventory.csv` (claves `replaced_files` y `replaced_note` de `config/config.yml`), en el atributo `nota_reemplazo` de `prob_exceedance.nc` y en `docs/correccion_c0XM.md`.

### Archivos con HH 25-36
Además de los 24 archivos diarios habituales (HH 01-24), en las salidas de 2017, 2018 y 2019 hay archivos `p_HHh_CCM.res.nc` con HH de 25 a 36. Son pronósticos de ceniza de la hora 25 a la 36, porque se deseaba contar con 36 horas de pronóstico. Cada archivo, sea HH 01-24 o HH 25-36, es una simulación de 8 h con 1 h de erupción que comienza en la hora 11 + HH contada desde las 00 UTC del directorio (`RUN_START` = 11 + HH h; las cabeceras leídas son compatibles con esto). Para HH 25-36 el inicio cae al día siguiente (12:00 a 23:00 UTC). El inicio de un HH 30 del día D coincide con el de un HH 06 del día D+1, pero el depósito final no es idéntico (correlación de 0.70 a 0.89 en tres parejas): son simulaciones distintas. Suman 8 996 archivos en 2017, 3 219 en 2018 (ene-jun y oct-dic) y 1 767 en ene-feb de 2019 (3 escenarios). Hasta el 18-abr-2018 llegan a HH 36; desde el 19-abr-2018 solo hay HH 25. Los c0XM (`crea_IA.sh`, línea 32), HazardMaps (`hazard_maps.sh`, línea 20) y el censo de versión solo leen HH 01-24, así que el fechado y los denominadores de este repositorio no cambian. En una muestra de 2017 (66 archivos HH 25-36 y 33 de control HH 01-24, en 33 días de 11 meses; octubre no tiene extras), ambos tipos pasan de Fall3D 7.1 a 7.2 el mismo día: el último día con 7.1 es el 4 de julio de 2017 y el primero con 7.2 es el 5 de julio de 2017. Es una muestra, no un censo (el título se leyó con `grep` sobre la cabecera), y esa fecha no coincide con el cronograma de cambio de versión documentado antes. En muestras de 30 + 30 archivos (abril de 2018 y ene-feb de 2019) los 60 son Fall3D 7.2. La anomalía de 2 tiempos de `p_30h_03M` en abril de 2018 (17 de 17 días) no aparece en 2017 (10 tiempos en tres días); sigue sin comprobarse si los demás extras de abril de 2018 están truncados.

## Qué detecta el código en cada archivo
Nada se fija por año; todo se lee del archivo (`python/popo_io.py`, `R/00_utils.R`):

1. **Variable:** la primera de `variable_candidates` (`LOAD`, `tephra_grn_load`) que exista. Si no hay ninguna, error con la lista de variables del archivo.
2. **Dimensiones y rejilla:** número de registros, `lat` y `lon` según las dimensiones reales de la variable (no se asume 100 × 100 ni 8760 registros). El área de celda se calcula con la rejilla de cada archivo (o con la rejilla común, si se interpola).
3. **Versión de Fall3D:** `TITLE` → "7.2"; `Code_version` o `source` → "8" (versión completa, p. ej. 8.2.1, en `fall3d_version_full`). Si un archivo v8 no trae esos atributos, se deduce "8" solo si la variable es `tephra_grn_load`; si no, queda "desconocida" con aviso, y se puede fijar con `version_override: ["2024:8"]`.
4. **Tiempo de cada registro:**
   - `horas` escalar o constante (2018-2023, vale 0): el registro `i` (desde 0) es la hora `AAAA-01-01 00:00 + i h`. Esta correspondencia fue **confirmada por el autor de los datos**.
   - `horas` con un valor por registro (v8): se usa ese valor. Si difiere del índice (huecos: crea_IA.sh omite las horas que faltan) se avisa cuántos registros difieren. Si no es entero, creciente y dentro del año, se avisa y se usa el índice.
5. **Valores ausentes:** no finitos, enmascarados o `>= fill_limit` (1e30). Un registro sin ningún valor válido no se cuenta como pronóstico.

## Años completos, parciales y con huecos
El estado de cada año se calcula de las horas con datos (`file_inventory.csv`):

- `completo`: hay datos en las 8760 horas (8784 en bisiesto).
- `parcial`: la última hora con datos es anterior al 31 de diciembre 23:00. La nota indica la fecha de esa hora (p. ej. `parcial (hasta 2025-11-20 13:00)`).
- `con huecos`: llega a fin de año pero faltan horas intermedias (`n_missing_hours`).

Los años parciales no se comparan directamente con años completos (ver `metodologia.md`).

## Inventario verificado (24 archivos, 2018-2025)
| Años | Formato | Variable | Rejilla | Registros | `horas` | Versión (atributo) |
|---|---|---|---|---|---|---|
| 2018, 2019, 2021-2023 | NetCDF clásico 64-bit offset | `LOAD` | 100 × 100 | 8760 | escalar 0 → índice | 7.2 (`TITLE`) |
| 2020 | ídem | `LOAD` | 100 × 100 | 8784 | escalar 0 → índice | 7.2 (`TITLE`) |
| 2024 | NetCDF-4/HDF5 | `LOAD` | 101 × 101 | 8784 | 0..8783 | 8.0.1 (`source`) |
| 2025 | NetCDF-4/HDF5 | `LOAD` | 101 × 101 | 8760 | 0..8759 | 8.2.1 (`Code_version`) |

- Todos los años están completos. En **c05M-2024**, las horas 2024-03-06 02:00 y 03:00 UTC (registros 1562 y 1563, salidas `p_03h_05M` y `p_04h_05M` del 6 de marzo) se calcularon con el WRF del 5 de marzo, porque con el del mismo día Fall3D no resolvió la pluma (`plumeBPT_solve_plume`). El resto de las horas usa el WRF del mismo día.
- **2025 está completo** (8760 h, hasta 2025-12-31 23:00).
- Sin `_FillValue`, sin NaN ni valores de relleno en ningún archivo.
- Los archivos 7.2 tienen valores negativos muy pequeños (ruido numérico, mínimo −0,043 kg/m2); v8 no tiene negativos. No cuentan como excedencia.
- La versión de v8 se toma de los atributos globales del archivo anual, que `ncrcat` copia de la primera salida del año. Si un año mezcla salidas 8.0.1 y 8.2.1 (2024 se completó con 8.0.1), el archivo no lo distingue; en las pruebas de regeneración ambas versiones coincidieron (diferencia < 1e-7 kg/m2 con el mismo WRF).
- Los archivos 7.2 anteriores de 2024 (2290 h, hasta 2024-04-05) fueron sustituidos por los v8.
