# Tutorial de GeoChemImp (Diagrama TAS)

Guía paso a paso de la interfaz gráfica. El programa abre con la base
de datos de ejemplo (`muestras_mayores.xlsx`) ya cargada y graficada.

## 1. La ventana

```
┌────────────────────────────────────────────────────────────┐
│ GeoChemImp                                          _  □  x│
├────────────────────────────────────────────────────────────┤
│ Archivo   Edicion   Opciones   Ayuda                       │
├────────────────────────────────────────────────────────────┤
│   muestras_mayores.xlsx                                    │
├───────────────────────┬────────────────────────────────────┤
│   Base de Datos       │    Visualización de datos          │
│  (tabla editable)     │                                    │
│                       │      (diagrama TAS)                │
└───────────────────────┴────────────────────────────────────┘
```

- **Panel izquierdo — Base de Datos:** tabla editable. Es la misma base
  que se grafica: lo que escribes aquí aparece en el diagrama.
- **Panel derecho — Visualización:** el diagrama TAS.
- La barra gris bajo los menús muestra el archivo cargado.
- La división entre paneles se arrastra con el splitters central.

## 2. Cargar tus datos

**Archivo → Abrir datos...** (`Ctrl+O`)

Formatos aceptados: `.xlsx`, `.xls`, `.csv`, `.txt`, `.tsv`, `.dat`,
`.tab`, `.json`.

El programa reconoce las columnas automáticamente (sin mayúsculas ni
acentos de por medio):

- `Grupo` (o `Muestra`, `Sample`, `Id`, `Nombre`, `Rock`) identifica
  filas y agrupa puntos.
- Óxidos en wt %: `SiO2`, `Al2O3`, `Fe2O3T`, `CaO`, `MgO`, `Na2O`,
  `K2O`, `TiO2`, `MnO`, `P2O5`, `LOI`.
- **Mínimo indispensable:** `SiO2`, `Na2O` y `K2O`.

> Si no hay columna `Grupo`, la primera columna se toma como Grupo.

**Archivo → Nueva base de datos (vacía)** (`Ctrl+N`) crea una tabla
nueva con las columnas de óxidos + `LOI` y una fila en blanco.

## 3. Editar la tabla

Todo se edita directo en la tabla (doble clic en la celda):

- Escribir valores numéricos en las celdas de óxidos.
- **Edicion → Agregar fila / Agregar columna** (`Eliminar fila(s)` y
  `Eliminar columna(s)` hacen lo inverso, sobre las filas/columnas
  seleccionadas).
- **Edicion → Deshacer / Rehacer** (`Ctrl+Z` / `Ctrl+Y`): hasta 50
  pasos, incluyendo ediciones de celda.
- **Edicion → Agrupar datos** ordena las filas por grupo (orden de
  primera aparición); **Desagrupar** restaura el orden anterior a
  agrupar.
- El diagrama se recalcula solo; si algo quedó a medias,
  **Archivo → Recalcular diagrama** (`Ctrl+R`).

## 4. Guardar

**Archivo → Guardar tabla como...** (`Ctrl+S`) — `.xlsx`, `.csv`,
`.json` o texto tabulado. El índice (Grupo/Muestra) se preserva.

## 5. El diagrama

- **Ejes:** SiO₂ (%) horizontal (38–80) vs Na₂O+K₂O (%) vertical
  (0–16).
- **Normalización anhidra:** los óxidos de cada fila se reescalan a
  100 % usando los óxidos presentes (`100/suma`). No necesitas
  normalizar tus datos antes.
- **Campos:** los 15 campos de Le Maitre (2020) con sus etiquetas.
- **Puntos:** un color y marcador por grupo (ciclo automático),
  leyenda arriba a la derecha con los grupos.

## 6. Límites alcalina/subalcalina

**Opciones → Límites alcalina/subalcalina** — tres curvas con
check individual (las tres activas por defecto):

| Curva | Estilo por defecto |
|---|---|
| Kuno (1966) | punteada, círculos `o` |
| MacDonald (1968) | recta, cruces `+` |
| Irvine & Baragar (1971) | discontinua, triángulos `^` |

Desmarca la(s) que estorben; el gráfico se actualiza al instante.

## 7. Diálogo de Estilo

**Edicion → Estilo...** (`Ctrl+E`), dos grupos de controles:

- **Líneas (límites de las series):** estilo (sólida/discontinua/
  punteada/trait), color y grosor — aplica a las tres curvas de
  serie. Cada curva conserva su marcador distintivo (`o`, `+`, `^`).
- **Marcadores (puntos de datos):** marcador, color y tamaño — aplica
  solo a los puntos de datos. En *Automático (por grupo)* cada grupo
  recibe un color y marcador del ciclo; en *Ninguno* se ocultan.

Pulsa **Aplicar** para ver el resultado.

## 8. Exportar la figura

**Opciones → Exportar figura (PNG)...** — elige carpeta, nombre y
resolución. La figura se exporta como está en pantalla (campos,
curvas, grupos y leyenda).

## 9. Atajos de teclado

| Atajo | Acción |
|---|---|
| `Ctrl+N` | Nueva base de datos |
| `Ctrl+O` | Abrir datos |
| `Ctrl+S` | Guardar tabla como |
| `Ctrl+R` | Recalcular diagrama |
| `Ctrl+Q` | Salir |
| `Ctrl+Z` / `Ctrl+Y` | Deshacer / Rehacer |
| `Ctrl+E` | Diálogo de Estilo |

## 10. Ejecutar sin interfaz instalada (opcional)

```bash
# Linux
chmod +x GeoChemImp && ./GeoChemImp

# Windows: doble clic en GeoChemImp.exe
```

Para compilar tu propia versión: `build_exe.bat` (Windows) o
`./build_exe.sh` (Linux), o bien el workflow de GitHub Actions que
compila en las dos plataformas. Detalles en el [README](README.md).