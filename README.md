# Final project

Aplicación web basada en Inteligencia Artificial desarrollada en **Python** y **Flask** que analiza texto en inglés utilizando la biblioteca **IBM Watson NLP** (`EmotionPredict`) para identificar las puntuaciones de cinco emociones principales (*anger*, *disgust*, *fear*, *joy*, *sadness*) y determinar la emoción dominante.

## Características principales

* **Detección de emociones con IA:** Consume el servicio de Watson NLP para evaluar el texto ingresado y devolver un diccionario estructurado con las cinco emociones y la clave `dominant_emotion`.
* **Arquitectura empaquetada:** Lógica principal modularizada dentro del paquete Python `EmotionDetection`.
* **Despliegue web con Flask:** Servidor web en el puerto `5000` con interfaz gráfica (`index.html`) y endpoint `/emotionDetector`.
* **Manejo de errores:** Validación de entradas en blanco o inválidas (código de estado HTTP `400`), devolviendo `None` en las puntuaciones y mostrando el mensaje `"Invalid text! Please try again!"` en la interfaz.
* **Pruebas unitarias:** Suite de pruebas con `unittest` para validar la detección correcta de las cinco emociones.
* **Calidad de código:** Análisis estático ejecutado con `pylint` logrando una puntuación de **10.00/10** en `server.py`.

## Estructura del proyecto

```text
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py              # Inicialización del paquete
│   └── emotion_detection.py     # Función emotion_detector y manejo de estado 400
├── static/                      # Archivos estáticos (JS/CSS) de la interfaz
├── templates/
│   └── index.html               # Interfaz web principal
├── server.py                    # Aplicación Flask y rutas web
├── test_emotion_detection.py    # Pruebas unitarias
└── README.md                    # Documentación del proyecto