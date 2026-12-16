# Actividad 2. Propuesta de un sistema inteligente autónomo: prototipo de factibilidad

En la Actividad 2 usted formula las Fases I y II de un proyecto de sistema inteligente autónomo sobre la Plantilla de Gestión Integral de Proyectos. En el Paso 3 de la guía construye un prototipo que demuestra que el modelo formal de la sección 6.1 de su proyecto se puede resolver. Esta carpeta contiene la base de ese prototipo.

## Archivo que debe descargar

| Archivo | Para qué sirve |
|---|---|
| `prototipo_base.ipynb` | Notebook de Google Colab con la estructura del prototipo: descripción del modelo, definición de parámetros, verificación y resolución con Value Iteration o con filtro bayesiano. |

Para descargarlo, ábralo en esta carpeta y use el botón de descarga (ícono de flecha hacia abajo, arriba a la derecha). La Plantilla de Gestión Integral de Proyectos está en los recursos obligatorios de la guía de actividades.

## Cómo usar el notebook

1. Ingrese a [Google Colab](https://colab.research.google.com), seleccione **Archivo > Subir notebook** y cargue `prototipo_base.ipynb`.
2. Ejecute la primera celda para verificar que todo funciona.
3. Reemplace el ejemplo (inventario de una farmacia) por los estados, acciones y parámetros de su proyecto: como mínimo 3 estados y 2 acciones. Los parámetros pueden ser hipotéticos, pero debe documentar de dónde salen.
4. Resuelva el modelo con la opción que corresponda a su sección 6.1:
   - **Opción A (MDP):** Value Iteration.
   - **Opción B (POMDP):** filtro bayesiano.
5. Pegue en el notebook la función que usted programó en la Actividad 1 (`value_iteration` o `actualizar_creencia`).
6. Responda las preguntas de análisis y lleve la captura de los resultados y su interpretación al anexo del documento del proyecto.

## Entrega

La entrega se hace solo en la plataforma, en las fechas establecidas:

- El documento del proyecto en PDF.
- El notebook del prototipo ejecutado de principio a fin (archivo `.ipynb`). Para descargarlo desde Colab, use **Archivo > Descargar > Descargar .ipynb**.

Nombre los archivos con la nomenclatura `SIA_M1_A2_Apellido_Nombre`. No suba su trabajo a este repositorio.
