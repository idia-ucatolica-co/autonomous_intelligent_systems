# Actividad 2. Proyecto integrador, segunda entrega: implementación, gobierno y seguimiento del agente autónomo (Fases III y IV)

En la Actividad 2 usted implementa el agente de su proyecto, lo evalúa con métricas definidas de antemano, propone su esquema de gobierno y hace seguimiento al proyecto, sobre la Fase III (secciones 13 a 16) y la Fase IV (sección 17) de la Plantilla de Gestión Integral de Proyectos. Según las características de su problema, elige una de dos rutas:

- **Ruta A. Aprendizaje por refuerzo:** un entorno simulado compatible con Gymnasium, un agente tabular y uno de Deep RL, comparados con una línea base.
- **Ruta B. Arquitectura agéntica:** un agente con herramientas sobre un modelo de lenguaje abierto, evaluado con tareas de prueba y pruebas de inyección de instrucciones.

## Archivos que debe descargar

| Archivo | Para qué sirve |
|---|---|
| `ruta_a_base.ipynb` | Notebook base de la Ruta A: plantilla del entorno simulado en Gymnasium, línea base ajustada, Q-learning, DQN, métricas, prueba de robustez y un mecanismo de gobierno. |
| `ruta_b_base.ipynb` | Notebook base de la Ruta B: modelo de lenguaje abierto ya configurado, datos sintéticos, tres herramientas, ciclo del agente con límites y registro, tareas de prueba, pruebas de inyección, métricas y mecanismos de gobierno. |

Descargue solo el notebook de su ruta. Para descargarlo, ábralo en esta carpeta y use el botón de descarga (ícono de flecha hacia abajo, arriba a la derecha). La Plantilla de Gestión Integral de Proyectos está en los recursos obligatorios de la guía de actividades.

Los dos notebooks traen un ejemplo completo y funcional: la reposición de medicamentos en una farmacia de barrio, el mismo caso del prototipo del Módulo 1. Usted debe reemplazar el ejemplo por el problema de su proyecto. Las celdas que debe adaptar están marcadas con "Adapte a su proyecto".

## Cómo trabajar en Google Colab

1. Ingrese a [Google Colab](https://colab.research.google.com) con una cuenta de Google. No necesita instalar nada.
2. Seleccione **Archivo > Subir notebook** y cargue el notebook de su ruta.
3. **Solo en la Ruta B:** active la GPU en **Entorno de ejecución > Cambiar tipo de entorno de ejecución > GPU T4**. El notebook descarga el modelo Qwen2.5-1.5B-Instruct (unos 3 GB) al ejecutar la segunda celda. Sin GPU el notebook funciona, pero la evaluación completa puede tardar más de una hora. Como alternativa, puede ejecutar el modelo en su propio computador con [Ollama](https://ollama.com).
4. Ejecute la primera celda para verificar que todo funciona y siga las secciones en orden. Cada sección corresponde a un paso de la guía e indica la sección del módulo que debe consultar.

Si prefiere trabajar en su computador con Jupyter, necesita Python 3 y las librerías `numpy`, `matplotlib`, `torch` y `gymnasium` (Ruta A) o `torch`, `transformers` y `accelerate` (Ruta B).

## Relación con la guía de actividades

| Sección del notebook | Paso de la guía | Ruta A | Ruta B |
|---|---|---|---|
| Paso 2 | Entorno simulado y datos (sección 13 de la plantilla) | Entorno compatible con Gymnasium | Datos sintéticos, al menos 20 tareas de prueba y documentos con inyección de instrucciones |
| Paso 3 | Implementación del agente (sección 14) | Línea base ajustada, Q-learning y DQN con 5 semillas; PPO opcional con Stable-Baselines3 | Tres herramientas, ciclo del agente con límites y registro, y línea base sin herramientas |
| Paso 4 | Métricas y resultados (sección 15) | Recompensa media y dispersión, curvas de aprendizaje, eficiencia en muestras y robustez | Éxito, costo, latencia, consistencia, escalamiento e inyección |
| Paso 5 | Riesgos y gobierno de IA (sección 16) | Envoltura con límite, escalamiento al humano y registro | Bloqueo, confirmación humana y registro de ejecución |

Los Pasos 1, 5 y 6 se desarrollan en la plantilla, salvo la demostración en código del Paso 5. El Paso 6, Seguimiento y control del proyecto, corresponde a la sección 17.

## Entrega

La entrega se hace solo en la plataforma, en las fechas establecidas:

- El documento en PDF elaborado sobre la Plantilla de Gestión Integral de Proyectos.
- El notebook de su ruta ejecutado de principio a fin (archivo `.ipynb`), con el código documentado. Para descargarlo desde Colab, use **Archivo > Descargar > Descargar .ipynb**.

Incluya como anexos del PDF los resultados numéricos y, en la Ruta B, ejemplos de los registros de ejecución sin claves de acceso ni datos personales. Nombre los archivos con la nomenclatura `SIA_M2_A2_Apellido_Nombre`. No suba su trabajo a este repositorio.
