# Asistente Inteligente para el Apoyo de Personas Mayores

Avance del proyecto. Tecnológico Nacional de México, Campus Chilpancingo.

**Integrantes:** Castro Suastegui Jeyra · Miranda Castañeda Aranza Monserrat

Prototipo de asistente por voz para adultos mayores: recordatorios de medicamentos y citas, alerta automática a un familiar ante una emergencia y reconocimiento de medicamentos por foto con YOLOv8.

## Contenido

| Archivo | Qué es |
|---|---|
| `index.html` | Página del proyecto con una demo en vivo del asistente (corre en el navegador) |
| `Asistente_IA_Adultos_Mayores.ipynb` | Notebook completo para Google Colab |

## Demo en la página

El módulo de comprensión de lenguaje del notebook (base de conocimiento, TF-IDF de palabras y caracteres, similitud del coseno y umbral de 0.20) está traducido a JavaScript y da las mismas puntuaciones. La página también incluye:

- voz de entrada y salida con el navegador (el modo manos libres necesita Chrome),
- recordatorios y aviso al familiar de cada persona,
- evaluación con las frases de validación y de prueba.

El módulo de visión (YOLO) necesita Python y GPU, así que solo corre en Colab.

## Publicar con GitHub Pages

1. Sube `index.html` y el notebook a la raíz del repositorio (rama `main`).
2. Ve a **Settings → Pages**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
3. Unos minutos después la página queda publicada en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
