## Proyecto final: Simulación Monte Carlo de entregas a domicilio

[Consultar notebook ejecutado](./Proyecto_Final_Monte_Carlo_Entregas_JGamero.ipynb)

**Objetivo:** evaluar el tiempo total de entrega y la probabilidad de
superar 45 minutos mediante un modelo con preparación, distancia,
velocidad efectiva y demoras adicionales.

Se simulan 10 000 pedidos por escenario con semilla 42. Se comparan
condiciones base, congestión y preparación mejorada, y se incluyen
comparaciones pareadas, verificación teórica, convergencia Monte Carlo
y sensibilidad de preparación y velocidad.

Los datos y parámetros son ilustrativos.

**Ejecución:** abrir el notebook en Google Colab y seleccionar
“Entorno de ejecución → Ejecutar todas”.

**Dependencias:** Python, NumPy, pandas, Matplotlib y SciPy.
No se requieren archivos de datos externos.

# Estimación bayesiana del riesgo de retraso en entregas a domicilio

[Tarea 2 — Notebook ejecutado](./Tarea_2_MCMC_Tiempos_de_Entrega.ipynb)

**Curso:** Simulación Estocástica · Maestría en Estadística Aplicada · UJED  
**Estudiante:** Jesús Feliciano Gamero Morgan

## Objetivo y variable de estudio

Estimar la probabilidad de que un pedido nuevo tarde más de 45 minutos
y cuantificar la incertidumbre sobre ese riesgo. La variable de estudio
es el tiempo total de entrega, medido en minutos. El ejercicio utiliza
200 tiempos simulados y un umbral ilustrativo de 45 minutos.

## Modelo y algoritmo

Se ajusta un modelo lognormal para los tiempos de entrega. Se implementa
Metropolis–Hastings con una propuesta normal de caminata aleatoria,
cuatro cadenas y semilla base 42. Se evalúan las trayectorias, la
autocorrelación, R-hat, el tamaño efectivo de muestra y el error estándar
de Monte Carlo.

## Resultado principal

La probabilidad predictiva de retraso fue de 16.26 %. El intervalo
de credibilidad del 95 % para el riesgo fue de 12.35 % a 20.67 %.
Los resultados corresponden al escenario simulado.

## Cómo reproducir el análisis

1. Abre el archivo `.ipynb` en Google Colab.
2. Selecciona **Entorno de ejecución → Ejecutar todas**.
3. Revisa las tablas y gráficas que genera el notebook.

El código está escrito en Python y utiliza NumPy, pandas, Matplotlib,
SciPy y ArviZ. Los datos se generan dentro del notebook; no se requieren
archivos externos.
