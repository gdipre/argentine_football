# Lectura inicial del proyecto

Fecha: 2026-06-25

## Objetivo practico

Reemplazar `codigo.py`, que viene de un notebook de Colab, por scripts Python
locales, reproducibles y separados por responsabilidad: carga/preparacion,
exploracion, ajuste de modelos, simulacion y exportacion.

## Ambiente

Se creo un proyecto `uv` con Python 3.12 y estas dependencias principales:

- pandas
- numpy
- openpyxl
- matplotlib
- seaborn
- scipy
- statsmodels

Usar:

```bash
uv run python <script.py>
```

Para graficos en este entorno conviene usar cache local:

```bash
MPLCONFIGDIR=.cache/matplotlib uv run python <script.py>
```

## Que hace `codigo.py`

`codigo.py` es un notebook exportado, no un modulo. Al ejecutarse corre todo:
carga datos, prepara variables, ajusta modelos, simula torneos, exporta CSV y
muestra graficos.

Flujo principal:

1. Importa librerias y fija parametros globales:
   `SEMILLA`, `N_SIMULACIONES`, `T_EST`, `VAL_START`, `FORMULA`, `XI_GRILLA`.
2. Carga datos desde Google Sheets/Colab, no desde `datos/`.
3. Normaliza algunos nombres de equipos con `TEAM_NAME_MAP`.
4. Construye `neutral_ground` e `is_copa`.
5. Excluye `Torneo Clausura — Regular season` del entrenamiento.
6. Transforma partidos a formato largo con dos filas por partido:
   una observacion para goles del local y otra para goles del visitante.
7. Define zonas 2025, clasicos e interzonales.
8. Intenta cargar el fixture real del Clausura 2025 desde rutas de Colab.
9. Ajusta cuatro modelos:
   - M1: Poisson sin ponderacion temporal.
   - M2: Poisson con ponderacion temporal.
   - M3: Binomial negativa sin ponderacion, con alpha estimado.
   - M4: Binomial negativa ponderada, con alpha fijado desde M3.
10. Selecciona xi por log-score OOS usando Apertura 2025 como validacion.
11. Selecciona un modelo final con reglas heuristicas basadas en LRT y mejora OOS.
12. Simula Clausura 2025 por Monte Carlo.
13. Calcula probabilidades de campeon del Clausura y campeon de liga.
14. Hace una comparacion de robustez M1-M4.
15. Exporta resultados a rutas de Colab o `/mnt/user-data/outputs/`.
16. Al final agrega un grafico observado vs predicho para M1/M2.

## Problemas importantes de `codigo.py`

- Mezcla definiciones con ejecucion. No se puede importar sin correr todo.
- Depende de Google Colab (`google.colab`, `display`, rutas `/content/...`).
- No usa las planillas locales de `datos/`.
- Repite grandes bloques de comentarios en muchas secciones.
- El fallback de fixture es peligroso: si no encuentra fixture real, genera
  todos los cruces intra-zona mas 30 interzonales. Eso produce 240 partidos,
  no los 195 partidos reales del Clausura regular.
- La validacion de fixture dice que espera unos 27 interzonales reales, aunque
  las constantes hardcodeadas definen 30 cruces.
- `run_monte_carlo` declara variables de clasificacion, pero no las calcula.
  Luego la seccion 13.2 re-ejecuta simulaciones sin guardar clasificaciones.
- `df_copa_jugados` esta hardcodeado vacio; sirve para simulacion ex ante, pero
  no para evaluar contra resultados reales si ya estan en `basetotal.xlsx`.
- Exporta a directorios que no son del repo.
- Usa estado global intensivamente (`M1`, `M2`, `model_params`, `teams_all`,
  `baseline_idx`, etc.).

## Datos locales

Hay dos archivos:

- `datos/basetotal_casi.xlsx`: 2635 filas, fechas 2020-10-30 a 2025-06-01.
- `datos/basetotal.xlsx`: 2830 filas, fechas 2020-10-30 a 2025-10-27.

Ambos tienen las mismas 11 columnas:

- `date`
- `home_team`
- `away_team`
- `home_score`
- `away_score`
- `season`
- `league`
- `round`
- `match_week`
- `tournament_phase`
- `match_phase`

La diferencia exacta entre ambos son 195 filas:

- Todas pertenecen a `Torneo Clausura — Regular season`.
- Todas son `Liga Profesional`.
- Rango de fechas: 2025-07-11 a 2025-10-27.
- `match_week` entre 1 y 13.

Interpretacion probable:

- `basetotal_casi.xlsx` es la base para entrenar antes del Clausura 2025.
- `basetotal.xlsx` es la base completa, util para tomar fixture/localia y
  eventualmente evaluar contra resultados reales del Clausura.

## Calidad basica observada

En ambos archivos:

- No hay filas completamente duplicadas.
- No hay duplicados por clave aproximada
  (`date`, `home_team`, `away_team`, `season`, `league`, `round`).
- No hay goles negativos.
- No hay partidos donde local y visitante sean el mismo equipo.
- El maximo de goles observado en una celda es 8.
- `match_week` tiene 47 faltantes; corresponden a fases eliminatorias o play-offs,
  no a fase regular.

Equipos:

- Hay 33 equipos historicos luego de normalizar nombres.
- Los 30 equipos de las zonas 2025 aparecen en los datos.
- Los equipos historicos fuera de zonas 2025 son: Arsenal, Colon, Patronato.

Nombres que hay que normalizar:

- `Arg Juniors` -> `Argentinos Juniors`
- `Cen. Córdoba–SdE` -> `Central Córdoba (SdE)`
- `Estudiantes–LP` -> `Estudiantes (LP)`
- `Gimnasia–LP` -> `Gimnasia y Esgrima La Plata`
- `Ind. Rivadavia` -> `Independiente Rivadavia`
- `Newell's OB` -> `Newell's Old Boys`
- `Unión` -> `Unión de Santa Fe`
- `Atlé Tucumán` -> `Atlético Tucumán`
- `Defensa y Just` -> `Defensa y Justicia`
- `San Martín de San Juan` -> `San Martín (SJ)`
- `Talleres` -> `Talleres (Córdoba)`

## Clausura 2025 local

En `basetotal.xlsx`, el Clausura regular tiene:

- 195 partidos.
- 30 equipos.
- 13 partidos por equipo.
- Entre 5 y 8 partidos de local por equipo.
- 168 partidos intra-zona.
- 27 partidos interzonales.

Esto confirma que para simular el Clausura no hay que generar cruces desde cero
si se dispone de `basetotal.xlsx`; conviene usar esas 195 filas como fixture
real, ignorando los goles cuando se haga simulacion ex ante.

## Proxima arquitectura sugerida

Separar en scripts/modulos:

- `src/tesina_futbol/data.py`: carga, normalizacion y validaciones.
- `src/tesina_futbol/features.py`: formato largo y variables de modelo.
- `src/tesina_futbol/models.py`: ajuste M1-M4, metricas y seleccion.
- `src/tesina_futbol/fixture.py`: zonas, fixture Clausura, validacion.
- `src/tesina_futbol/simulation.py`: simulacion de partidos/torneo.
- `scripts/explorar_datos.py`: reporte descriptivo reproducible.
- `scripts/ajustar_modelos.py`: ajuste y exportacion de metricas.
- `scripts/simular_clausura.py`: Monte Carlo con parametros claros.

## Estado actual para revision

Actualizado: 2026-06-25.

### Archivos principales creados

- `notebooks/modelado_y_simulacion.qmd`: fuente principal nueva. Es un Quarto
  document legible que contiene el flujo completo de la notebook.
- `notebooks/modelado_y_simulacion.ipynb`: notebook generada desde el `.qmd`
  con `quarto convert notebooks/modelado_y_simulacion.qmd`.
- `original/codigo_colab_deprecado.py`: archivo original movido desde
  `codigo.py`; queda solo como referencia historica.
- `original/README.md`: aclara que el codigo original esta deprecado.
- `pyproject.toml`, `.python-version`, `uv.lock`: ambiente `uv`.
- `.gitignore`: ignora `.venv/`, `.uv-cache/`, caches y bytecode.

### Notebook nueva

La notebook/QMD esta ordenada asi:

1. Imports y configuracion.
2. Lectura y descripcion breve de datos.
3. Funciones necesarias:
   - carga y normalizacion;
   - variables de contexto;
   - formato largo equipo-partido;
   - ajuste Poisson y Binomial Negativa;
   - seleccion de `xi`;
   - prediccion de lambdas;
   - simulacion de fixture y playoffs.
4. Paso a paso del modelado:
   - prepara base pre-Clausura;
   - postula formula con San Lorenzo como referencia;
   - ajusta M1, M2, M3 y M4;
   - compara metricas;
   - selecciona modelo;
   - muestra coeficientes;
   - simula Clausura 2025 con fixture real extraido de `basetotal.xlsx`;
   - arma tabla general Apertura + Clausura simulado.

El `.qmd` es la fuente que conviene revisar y editar. El `.ipynb` se regenera.

Comando:

```bash
quarto convert notebooks/modelado_y_simulacion.qmd
```

### Decisiones tecnicas importantes

- Se usa `datos/basetotal_casi.xlsx` para entrenamiento/modelado ex ante.
- Se usa `datos/basetotal.xlsx` para obtener fixture/localia real del Clausura.
- No se usa el fallback viejo que inventaba el fixture, porque generaba 240
  partidos en vez de los 195 reales.
- La formula usada es:

```python
goals ~ HA_base + HA_copa_extra
        + C(team, Treatment('San Lorenzo'))
        + C(opponent, Treatment('San Lorenzo'))
```

- `San Lorenzo` queda como categoria de referencia reordenando las categorias
  antes de ajustar.
- M1/M2 son Poisson; M3/M4 son Binomial Negativa.
- M2/M4 usan ponderacion temporal por `xi`.
- La seleccion replica la logica del codigo original: LRT para BN vs Poisson y
  mejora OOS por ponderacion temporal.

### Modulos/scripts que tambien quedaron

Aunque la prioridad cambio a una notebook estatica, tambien quedaron modulos y
scripts separados:

- `src/tesina_futbol/constants.py`
- `src/tesina_futbol/data.py`
- `src/tesina_futbol/features.py`
- `src/tesina_futbol/fixture.py`
- `src/tesina_futbol/models.py`
- `src/tesina_futbol/pipeline.py`
- `src/tesina_futbol/simulation.py`
- `src/tesina_futbol/standings.py`
- `scripts/explorar_datos.py`
- `scripts/ajustar_modelos.py`
- `scripts/simular_clausura.py`

No son necesarios para ejecutar la notebook nueva, porque el `.qmd` es
autocontenido. Se pueden revisar, mantener o borrar mas adelante.

### Validaciones corridas

Se verifico:

- `quarto convert notebooks/modelado_y_simulacion.qmd` genera
  `notebooks/modelado_y_simulacion.ipynb`.
- El `.ipynb` generado es JSON valido y las celdas de codigo compilan.
- `uv run --offline --cache-dir .uv-cache python -m compileall src scripts`
  compila los modulos/scripts.
- `uv run --offline --cache-dir .uv-cache python scripts/explorar_datos.py`
  corre correctamente y confirma:
  - `basetotal.xlsx`: 2830 filas;
  - `basetotal_casi.xlsx`: 2635 filas;
  - diferencia exacta: 195 filas del Clausura 2025 regular;
  - fixture Clausura: 195 partidos, 30 equipos, 13 partidos por equipo.

No se ejecuto completa la notebook hasta el final porque el ajuste M1-M4 y la
simulacion de 5000 iteraciones pueden tardar. La validacion hecha fue estatica
y de carga de datos.

### Cosas que conviene revisar

- Si la definicion de `neutral_ground` para fases eliminatorias coincide con la
  tesis y con la realidad del torneo.
- Si `HA_copa_extra` deberia valer 1 en el Clausura 2025. El codigo original
  simulaba esos partidos con `is_copa=1`; la notebook conserva esa convencion.
- Si la regla de seleccion automatica del modelo debe quedarse como en el codigo
  original o ser reemplazada por una decision metodologica mas explicita.
- Si la tabla general Apertura + Clausura debe usar solo puntos o tambien otros
  criterios de desempate.
- Si `N_SIMULACIONES = 5_000` alcanza para el informe final o conviene subirlo.
