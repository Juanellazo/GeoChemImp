# GeoChemImp — Diagrama TAS

Programa con interfaz gráfica en español para el **diagrama TAS**
(Total Alkalis–Silica, SiO₂ vs Na₂O+K₂O) de clasificación de rocas
ígneas, con los campos de **Le Maitre (2020)** y las tres curvas
limitantes alcalina/subalcalina: **Kuno (1966)**, **MacDonald (1968)**
e **Irvine & Baragar (1971)**.

<p align="center">
  <img src="img/vista_previa_gui.png" width="49%" alt="Vista previa de la interfaz">
  <img src="img/vista_previa_estilo.png" width="49%" alt="Vista previa con estilo personalizado">
</p>

## ¿Qué hace?

- **Clasificación TAS** de rocas ígneas con los 15 campos de límites de
  Le Maitre (2020), etiquetados dentro del diagrama.
- **Normalización anhidra automática**: los óxidos se recalculan a base
  100 % con los óxidos presentes en la tabla (factor 100/suma).
- **Datos por grupo**: cada grupo (p. ej. serie I, II, III…) se dibuja
  con su propio color y marcador, y va a la leyenda.
- **Curvas alcalina/subalcalina** conmutables desde *Opciones*:
  Kuno (1966) punteada con círculos, MacDonald (1968) recta con cruces,
  Irvine & Baragar (1971) discontinua con triángulos.
- **Base de datos editable** en la propia ventana (tabla tipo hoja de
  cálculo), con **deshacer/rehacer**, agrupar/desagrupar y agregar o
  eliminar filas y columnas.
- **Diálogo de Estilo**: el grupo *Líneas* dirige las curvas de límite
  de serie (estilo, color, grosor) y el grupo *Marcadores* dirige los
  puntos de datos (marcador, color, tamaño), con opción automática por
  grupo.
- **Exportar figura (PNG)** para el artículo o la práctica.
- Formatos de archivo: `.xlsx`, `.xls`, `.csv`, `.txt`, `.tsv`, `.dat`,
  `.tab` y `.json`.

## Instalación

### Opción A — Ejecutable (sin instalar nada)

- **Windows 10/11 (x64):** descarga `GeoChemImp.exe` (artifacts de
  [Actions](../../actions/workflows/build.yml) o releases) y ejecútalo
  con doble clic.
- **Linux (x64):** descarga `GeoChemImp`, dale permisos y ejecútalo:

  ```bash
  chmod +x GeoChemImp
  ./GeoChemImp
  ```

El ejecutable trae embebida la base de datos de ejemplo
(`data/muestras_mayores.xlsx`), así que arranca ya graficando.

### Opción B — Desde el código fuente

Requiere Python 3.10+ (Anaconda/Miniconda o del sistema):

```bash
pip install -r requirements.txt
python tas_gui.py
```

## Compilar tu propio ejecutable

| Plataforma | Cómo |
|---|---|
| **Windows** | Doble clic en `build_exe.bat` (necesita Python en el PATH). Resultado: `dist\GeoChemImp.exe` |
| **Linux/macOS** | `./build_exe.sh` (o `python -m PyInstaller GeoChemImp.spec --noconfirm`). Resultado: `dist/GeoChemImp` |
| **GitHub Actions** | Actions → *Build GeoChemImp* → *Run workflow* (o sube un tag `v*`): compila en runners de **Windows y Linux** a la vez y deja los dos binarios como artifacts descargables |

Los tres usan el mismo `GeoChemImp.spec` (PyInstaller *onefile*, sin
consola, datos de ejemplo embebidos).

## Formato de los datos

La primera hoja/tabla debe tener:

- Una columna **`Grupo`** (o `Muestra`/`Sample`/`Id`/`Nombre`/`Rock`)
  para identificar las muestras y agruparlas.
- Columnas de óxidos en **wt %**: `SiO2`, `Al2O3`, `Fe2O3T`, `CaO`,
  `MgO`, `Na2O`, `K2O`, `TiO2`, `MnO`, `P2O5` y `LOI` (acepta mayúsculas
  y minúsculas indistintamente).
- **Mínimo indispensable:** `SiO2`, `Na2O` y `K2O`. Los óxidos que
  falten simplemente no entran a la normalización.

Ejemplo (incluido en `data/muestras_mayores.xlsx`):

| Grupo | SiO2 | Al2O3 | Fe2O3T | CaO | MgO | Na2O | K2O | … |
|---|---|---|---|---|---|---|---|---|
| I | 47.2 | 15.1 | 9.8 | 9.9 | 5.4 | 2.6 | 0.7 | … |
| II | 52.3 | 16.0 | 7.9 | 8.1 | 2.6 | 4.2 | 1.4 | … |

## Tutorial

Guía completa paso a paso en [TUTORIAL.md](TUTORIAL.md): carga de
datos, edición de la tabla, menús, atajos de teclado, diálogo de
estilo, límites de serie y exportación.

## Referencias

- Le Maitre, R.W. (2020). *Igneous Rocks: A Classification and
  Glossary of Terms*. Cambridge (Fig. 3.3: límites de campos y curvas
  alcalina/subalcalina).
- Kuno, H. (1966). *Journal of Petrology* 7, 461–525.
- MacDonald, G.A. (1968). *Contributions to Mineralogy and Petrology*
  17, 218–236.
- Irvine, T.N. & Baragar, W.R.A. (1971). *Canadian Journal of Earth
  Sciences* 8, 523–548.

## Origen y contacto

El script original del diagrama (`Diagrama TAS.py`) fue escrito por el
autor durante sus clases de **Yacimientos Minerales** (Universidad de
Sonora), donde se usaba para el manejo de datos geoquímicos en las
prácticas. La versión con interfaz gráfica y los límites
alcalina/subalcalina de Le Maitre amplían ese script original.

**Contacto (profesor):**
Juan Manuel Hernández Cazares — juan.hernandez@unison.mx

## Licencia

[MIT](LICENSE) — Copyright (c) 2026 Juan M. Hernández C.