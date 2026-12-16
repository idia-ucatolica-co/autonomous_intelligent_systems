# Actividad 1. ¿Aprender o seguir la regla? Q-learning frente a DQN para el mantenimiento de Envases del Valle

En esta actividad usted compara, en un simulador de la planta de Envases del Valle S. A., la regla de mantenimiento que usa la empresa con dos agentes que aprenden: Q-learning tabular y DQN. Después diagnostica el comportamiento de los agentes, prueba qué pasa cuando la recompensa está mal especificada y emite una recomendación a la gerencia. Cada estudiante trabaja con una variante numérica propia.

## Archivo que debe descargar

| Archivo | Para qué sirve |
|---|---|
| `actividad1_base.ipynb` | Notebook de Google Colab con el simulador de la planta, Q-learning guiado y DQN guiado en PyTorch. Trae las celdas que usted debe completar, marcadas con `TODO`. |

Para descargarlo, ábralo en esta carpeta y use el botón de descarga (ícono de flecha hacia abajo, arriba a la derecha).

## Cómo identificar su variante

Su variante es el **último dígito de su documento de identidad** (0 a 9).

Ejemplo: si su documento es 1.023.456.787, su variante es la 7. Escriba `VARIANTE = 7` en la segunda celda del notebook. Los parámetros de las 10 variantes están en la guía de actividades y el notebook ya los trae: no tiene que escribirlos.

## Cómo trabajar en Google Colab

1. Ingrese a [Google Colab](https://colab.research.google.com) con una cuenta de Google. No necesita instalar nada.
2. Seleccione **Archivo > Subir notebook** y cargue `actividad1_base.ipynb`.
3. Ejecute la primera celda para verificar que todo funciona.
4. Escriba su variante en la segunda celda y desarrolle las Partes B a E en orden. Cada parte indica la sección del módulo que debe consultar.
5. El entrenamiento de DQN tarda varios minutos. No cierre la pestaña mientras una celda se ejecuta.

Si prefiere trabajar en su computador, puede usar Jupyter con Python 3 y las librerías `numpy`, `matplotlib` y `torch` (PyTorch).

## Relación con la guía de actividades

| Parte del notebook | Qué hace | Sección del módulo |
|---|---|---|
| Parte A | Elementos del problema en su variante y un episodio de ejemplo (el análisis va en el informe) | 1.1, 1.3 y 1.5 |
| Parte B | Líneas base, barrido de la regla de umbral y Q-learning con 3 y 10 intervalos | 1.2 y 1.4 |
| Parte C | DQN, cálculo a mano de tres transiciones, política en función del desgaste y tabla comparativa | 2.1 y 2.2 |
| Parte D | Curvas de aprendizaje, visitas, sensibilidad, robustez y fallos | 2.4 |
| Parte E | Agente entrenado con una recompensa que solo cuenta la producción | 1.5, 3.4 y 5.4 |
| Anexo | Resultados de todas las semillas | |

Las capturas de pantalla y las interpretaciones van en el informe técnico, según la estructura de la guía. La Parte F se desarrolla solo en el informe.

## Entrega

La entrega se hace solo en la plataforma, en las fechas establecidas:

- El informe técnico en PDF.
- El notebook ejecutado de principio a fin (archivo `.ipynb`). Para descargarlo desde Colab, use **Archivo > Descargar > Descargar .ipynb**.

Nombre los archivos con la nomenclatura `SIA_M2_A1_Apellido_Nombre`. No suba su trabajo a este repositorio.
