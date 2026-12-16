# Actividad 1. Del modelo a la decisión: agente de mantenimiento predictivo para Envases del Valle

En esta actividad usted modela y resuelve el agente de mantenimiento de una línea de producción de Envases del Valle S. A.: especifica el modelo estocástico de la línea, resuelve el MDP de mantenimiento con Value Iteration y sigue el estado de la línea con un filtro bayesiano. Cada estudiante trabaja con una variante numérica propia.

## Archivos que debe descargar

| Archivo | Para qué sirve |
|---|---|
| `actividad1_base.ipynb` | Notebook de Google Colab con las Partes A, B y C. Trae las celdas que usted debe completar, marcadas con `TODO`. |
| `variantes_actividad1.xlsx` | Datos numéricos de las 10 variantes: una hoja por variante, con los parámetros de las tres partes. |

Para descargar cada archivo, ábralo en esta carpeta y use el botón de descarga (ícono de flecha hacia abajo, arriba a la derecha).

## Cómo identificar su variante

Su variante es el **último dígito de su documento de identidad** (0 a 9).

Ejemplo: si su documento es 1.023.456.787, su variante es la 7. Use la hoja **Variante 7** del archivo de variantes y escriba `VARIANTE = 7` en el notebook.

## Cómo trabajar en Google Colab

1. Ingrese a [Google Colab](https://colab.research.google.com) con una cuenta de Google. No necesita instalar nada.
2. Seleccione **Archivo > Subir notebook** y cargue `actividad1_base.ipynb`.
3. Abra el panel **Archivos** (ícono de carpeta, en la barra de la izquierda) y suba `variantes_actividad1.xlsx`. Colab borra este archivo cuando se cierra la sesión: si vuelve otro día, súbalo de nuevo.
4. Ejecute la primera celda para verificar que todo funciona.
5. Escriba su variante en la segunda celda y desarrolle las Partes A, B y C en orden. Cada parte indica la sección del módulo que debe consultar.

Si prefiere trabajar en su computador, puede usar Jupyter con Python 3 y las librerías `numpy`, `pandas`, `openpyxl` y `matplotlib`. Guarde el archivo de variantes en la misma carpeta del notebook.

## Relación con la guía de actividades

| Parte del notebook | Qué hace | Sección del módulo |
|---|---|---|
| Parte A | Matriz de transición de la línea y distribución estacionaria | 2.1 |
| Parte B | MDP de mantenimiento resuelto con Value Iteration (γ = 0,9 y ε = 0,001) | 2.3, 4.1 y 4.2 |
| Parte C | Filtro bayesiano con las cinco lecturas del sensor de vibración | 3.3 |

Las capturas de pantalla y las interpretaciones van en el informe técnico, según la estructura de la guía.

## Entrega

La entrega se hace solo en la plataforma, en las fechas establecidas:

- El informe técnico en PDF.
- El notebook ejecutado de principio a fin (archivo `.ipynb`). Para descargarlo desde Colab, use **Archivo > Descargar > Descargar .ipynb**.

Nombre los archivos con la nomenclatura `SIA_M1_A1_Apellido_Nombre`. No suba su trabajo a este repositorio.
