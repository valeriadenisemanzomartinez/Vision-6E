# Vision-6E: Clasificador de Imágenes con MobileNetV2 🖼️🤖

Este repositorio contiene un proyecto de visión por computadora implementado en **Google Colab** (`.ipynb`). El sistema utiliza aprendizaje por transferencia (*Transfer Learning*) sobre la arquitectura preentrenada **MobileNetV2** para clasificar imágenes en categorías personalizadas.

## 📋 Descripción del Proyecto
El modelo fue entrenado para identificar y clasificar imágenes en 3 clases categorías: mi perro, peluche de totodile y tazas utilizando un conjunto de datos propio de 30 y 5 para pruebas imágenes divididas en 80% para entrenamiento y 20% para validación.

## 🛠️ Tecnologías y Arquitectura
* **Entorno:** Google Colab (Python 3)
* **Framework principal:** TensorFlow / Keras
* **Modelo base:** `MobileNetV2` (pesos preentrenados de `ImageNet`, capas congeladas)
* **Preprocesamiento:** Reescalado de píxeles a rango `[-1, 1]` e imágenes redimensionadas a `224x224` px.
* **Entrenamiento:** Optimizador `Adam`, función de pérdida `sparse_categorical_crossentropy`, `batch_size=16` durante **8 épocas**.
* **Visualización y métricas:** `NumPy`, `Matplotlib` y `Scikit-learn` (gráficas de exactitud y matriz de confusión).

<img width="573" height="403" alt="Captura de pantalla 2026-12-08 181024" src="https://github.com/user-attachments/assets/da370391-96f1-4967-a9ea-45d0fa5739cd" />
<img width="652" height="420" alt="idjfvnor" src="https://github.com/user-attachments/assets/963919f9-ab71-46e1-8c17-e9961ad52531" />

<img width="519" height="423" alt="defjbn" src="https://github.com/user-attachments/assets/a1d6bb4e-8a2d-4f4a-9762-04ccb8b281ef" />


## 📂 Estructura del Repositorio
```text
Vision-6E/
│
├── [clasificador_valeria].ipynb   # Notebook con el flujo completo de carga, entrenamiento y prueba
└── README.md                      # Documentación del proyecto


<img width="652" height="420" alt="idjfvnor" src="https://github.com/user-attachments/assets/9b5ca83e-1685-48df-b3ba-3b8b10d6dcb9" />

<img width="519" height="423" alt="defjbn" src="https://github.com/user-attachments/assets/12d2f6f1-31f9-4b77-a9e4-f7f0a8270171" />



