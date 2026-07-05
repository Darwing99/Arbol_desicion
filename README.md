# Clasificación de Solicitudes de Crédito con Árbol de Decisión

Proyecto de Machine Learning que entrena un Árbol de Decisión para clasificar solicitudes de crédito en `Rechazado`, `En espera` o `Aprobado`.

## Estructura del proyecto

```
Arbol_desicion/
├── notebook.ipynb                       # Código fuente completo
├── base_creditos_8000_historica.csv     # Base histórica de entrenamiento
├── data/
│   └── nuevas_solicitudes.csv           # Nuevas solicitudes a predecir
├── resultados/
│   └── resultados_credito.xlsx          # Excel de salida (se genera al ejecutar)
├── graficos/
│   ├── matriz_confusion.png             # Se genera al ejecutar
│   ├── importancia_variables.png        # Se genera al ejecutar
│   └── arbol_decision.png               # Se genera al ejecutar
└── requirements.txt
```

## Requisitos

- Python 3.10 o superior
- Paquetes listados en `requirements.txt`

## Instalación

1. (Opcional pero recomendado) Crear y activar un entorno virtual:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

2. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

## Ejecución

### Opción A: Jupyter Notebook / JupyterLab

1. Ubicarse en la carpeta del proyecto y lanzar Jupyter:

   ```bash
   jupyter notebook notebook.ipynb
   ```

2. Ejecutar todas las celdas en orden (`Kernel > Restart & Run All` o `Cell > Run All`).

### Opción B: VS Code

1. Abrir `notebook.ipynb` en VS Code con la extensión de Jupyter instalada.
2. Seleccionar el kernel de Python del entorno donde se instalaron las dependencias.
3. Ejecutar todas las celdas (`Run All`).

### Opción C: Desde la terminal, sin abrir la interfaz de Jupyter

```bash
python -m jupyter nbconvert --to notebook --execute --inplace notebook.ipynb
```

Esto ejecuta el notebook completo y guarda los resultados dentro del propio `.ipynb`.

## Qué genera la ejecución

Al correr todas las celdas, el notebook:

1. Carga y explora `base_creditos_8000_historica.csv`.
2. Preprocesa los datos (fechas, outliers, codificación de variables categóricas).
3. Divide en entrenamiento/prueba (75/25, estratificado).
4. Entrena un Árbol de Decisión con `GridSearchCV` para optimizar hiperparámetros.
5. Evalúa el modelo (accuracy, precisión, recall, F1, matriz de confusión).
6. Predice las solicitudes nuevas en `data/nuevas_solicitudes.csv`.
7. Exporta todo a `resultados/resultados_credito.xlsx` con las hojas:
   - Base Histórica
   - Predicciones Prueba
   - Nuevas Predicciones
   - Importancia Variables
   - Métricas Modelo
   - Matriz Confusión
8. Guarda las imágenes en `graficos/`:
   - `matriz_confusion.png`
   - `importancia_variables.png`
   - `arbol_decision.png`

## Notas

- Las carpetas `resultados/` y `graficos/` se crean automáticamente si no existen.
- Para predecir un nuevo lote de solicitudes, reemplazar el contenido de `data/nuevas_solicitudes.csv` (debe conservar las mismas columnas, sin la columna `Estado`) y volver a ejecutar el notebook.
