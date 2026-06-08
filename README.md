# Challenge GoodRabbit — Asignación de analistas a tareas

Solución al desafío técnico, organizada en tres partes:

1. Clasificación binaria del incumplimiento de SLA — `clasificacion_sla.ipynb`
2. Programación lineal entera para la asignación semanal — `programacion_lineal.ipynb`
3. Metaheurística (GRASP) para una instancia de mayor tamaño — `metaheuristica.ipynb`

## Estructura

```
GoodrabbitChallenge/
├── dataset/                     Datos de entrada (CSV) y diccionario de datos (readme.md)
├── clasificacion_sla.ipynb      Parte 1: clasificación
├── programacion_lineal.ipynb    Parte 2: optimización exacta (instancia mediana)
├── metaheuristica.ipynb         Parte 3: metaheurística (instancia grande)
└── README.md
```

## Requisitos

- Python 3.10 o superior.
- Dependencias:

Instalacion:  pip install -r requirements.txt

pandas numpy matplotlib scikit-learn pulp jupyter scipy


El solver CBC que usa la Parte 2 viene incluido con PuLP, sin instalación adicional.

## Cómo ejecutar

Desde la raíz del proyecto (la carpeta que contiene a `dataset/`), abrir cada notebook y
ejecutar todas las celdas en orden, o ejecutarlos desde la línea de comandos:

```
jupyter nbconvert --to notebook --execute --inplace clasificacion_sla.ipynb
jupyter nbconvert --to notebook --execute --inplace programacion_lineal.ipynb
jupyter nbconvert --to notebook --execute --inplace metaheuristica.ipynb
```

Los notebooks detectan la carpeta `dataset/` de forma automática. Las semillas aleatorias
están fijadas, por lo que los resultados son reproducibles entre corridas.
