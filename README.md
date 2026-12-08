# Vision-6E: Clasificador de Imágenes con MobileNetV2 🖼️🤖

Este repositorio contiene un proyecto de visión por computadora implementado en **Google Colab** (`.ipynb`). El sistema utiliza aprendizaje por transferencia (*Transfer Learning*) sobre la arquitectura preentrenada **MobileNetV2** para clasificar imágenes en categorías personalizadas.

## 📋 Descripción del Proyecto
El modelo fue entrenado para identificar y clasificar imágenes en 3 clases categorías: mi perro, peluche de totodile y tazas utilizando un conjunto de datos propio de **[total de fotos]** imágenes divididas en 80% para entrenamiento y 20% para validación.

## 🛠️ Tecnologías y Arquitectura
* **Entorno:** Google Colab (Python 3)
* **Framework principal:** TensorFlow / Keras
* **Modelo base:** `MobileNetV2` (pesos preentrenados de `ImageNet`, capas congeladas)
* **Preprocesamiento:** Reescalado de píxeles a rango `[-1, 1]` e imágenes redimensionadas a `224x224` px.
* **Entrenamiento:** Optimizador `Adam`, función de pérdida `sparse_categorical_crossentropy`, `batch_size=16` durante **8 épocas**.
* **Visualización y métricas:** `NumPy`, `Matplotlib` y `Scikit-learn` (gráficas de exactitud y matriz de confusión).

## 📂 Estructura del Repositorio
```text
Vision-6E/
│
├── [clasificador_valeria].ipynb   # Notebook con el flujo completo de carga, entrenamiento y prueba
└── README.md                      # Documentación del proyecto
