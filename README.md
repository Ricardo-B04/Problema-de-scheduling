# Problema de Scheduling de Exámenes - Algoritmo Genético

## 📋 Descripción

Este proyecto implementa un **Algoritmo Genético (AG)** para resolver el problema de scheduling de exámenes universitarios. El objetivo es asignar horarios a los exámenes de manera que ningún estudiante tenga dos exámenes programados a la misma hora.

El problema se modela como un **problema de coloración de grafos**, donde:
- **Nodos**: Representan los cursos/clases
- **Aristas**: Conectan cursos que comparten estudiantes (conflictos)
- **Colores**: Representan los horarios de examen
- **Objetivo**: Minimizar el número de colores (horarios) necesarios

## 🎯 Objetivos del Proyecto

1. Implementar un Algoritmo Genético para resolver el problema de scheduling
2. Resolver cada caso de prueba 5 veces
3. Registrar tiempo de procesamiento y calidad de solución
4. Reportar promedios agrupados por tamaño del problema
5. Visualizar el tiempo computacional
6. Presentar conclusiones

## 📁 Estructura del Proyecto

```
Problema de scheduling/
├── README.md                    # Este archivo
├── requirements.txt             # Dependencias del proyecto
├── Scheduling_AG.ipynb          # Notebook principal con la implementación
├── Grafo_20.csv                 # Grafo de conflictos - 20 clases
├── Grafo_30.csv                 # Grafo de conflictos - 30 clases
├── Grafo_50.csv                 # Grafo de conflictos - 50 clases
├── Grafo_75.csv                 # Grafo de conflictos - 75 clases
├── Grafo_100.csv                # Grafo de conflictos - 100 clases
├── resultados_detallados.csv    # Resultados de todas las ejecuciones
├── resultados_resumen.csv       # Resumen de promedios por tamaño
├── tiempo_computacional.png     # Gráfica de tiempos
└── calidad_solucion.png         # Gráfica de calidad
```

## 🧬 Algoritmo Genético - Componentes

| Componente | Descripción |
|------------|-------------|
| **Representación** | Vector de enteros donde cada posición representa una clase y el valor es el horario asignado |
| **Población** | 100 individuos |
| **Selección** | Torneo con k=3 |
| **Cruce** | Dos puntos (probabilidad 85%) |
| **Mutación** | Cambio de horario respetando restricciones (probabilidad 15%) |
| **Elitismo** | 10% de la población |
| **Reparación** | Operador que garantiza soluciones válidas |
| **Criterio de parada** | 500 generaciones o 100 generaciones sin mejora |

### Función de Fitness

$$\text{Fitness} = \text{Conflictos} \times 1000 + \text{Número de Horarios}$$

Se minimiza el fitness, priorizando soluciones sin conflictos.

## 🚀 Instalación y Ejecución

### Requisitos Previos
- Python 3.8+
- pip

### Instalación

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd "Problema de scheduling"

# Crear entorno virtual (opcional pero recomendado)
python -m venv .venv
source .venv/bin/activate  # En macOS/Linux
# .venv\Scripts\activate   # En Windows

# Instalar dependencias
pip install -r requirements.txt
```

### Ejecución

Abrir el notebook `Scheduling_AG.ipynb` en Jupyter o VS Code y ejecutar todas las celdas.

```bash
jupyter notebook Scheduling_AG.ipynb
```

## 📊 Resultados

El algoritmo fue ejecutado 5 veces para cada tamaño de problema:

| Tamaño | Horarios (promedio) | Tiempo (promedio) |
|--------|---------------------|-------------------|
| 20     | ~6-7                | < 1s              |
| 30     | ~7-8                | ~1s               |
| 50     | ~9-10               | ~2s               |
| 75     | ~10-12              | ~3-4s             |
| 100    | ~12-14              | ~5-6s             |

*Nota: Los valores exactos pueden variar entre ejecuciones.*

## 📈 Visualizaciones

El notebook genera las siguientes gráficas:
- **Tiempo computacional**: Muestra cómo escala el tiempo con el tamaño del problema
- **Calidad de solución**: Relación entre tamaño del problema y número de horarios necesarios

## 🔬 Conclusiones Principales

1. **Efectividad**: El AG encuentra consistentemente soluciones válidas (sin conflictos) para todos los tamaños de problema.

2. **Escalabilidad**: El tiempo de procesamiento crece de manera polinomial, no exponencial.

3. **Calidad**: El número de horarios crece sub-linealmente respecto al número de clases.

4. **Aplicabilidad**: Los tiempos de ejecución son prácticos para uso en planificación real.

## 🛠️ Tecnologías Utilizadas

- **Python 3.9+**
- **pandas** - Manejo de datos
- **numpy** - Operaciones numéricas
- **matplotlib** - Visualización

## 👨‍💻 Autor

Ricardo B.

## 📚 Referencias

- Holland, J. H. (1992). *Genetic Algorithms*. Scientific American.
- Goldberg, D. E. (1989). *Genetic Algorithms in Search, Optimization, and Machine Learning*.
- Problema de Coloración de Grafos - [Wikipedia](https://en.wikipedia.org/wiki/Graph_coloring)

## 📄 Licencia

Este proyecto es parte del curso de **Algoritmos Matemáticos Bioinspirados** del Tecnológico de Monterrey.
