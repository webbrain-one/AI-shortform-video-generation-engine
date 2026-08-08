

# Bot de Automatización de Video con IA 🎬

Un motor de generación de video local y persistente que crea videos cortos en formato 9:16 a partir de un tema de texto. Cuenta con dos avatares 2D que discuten el tema mediante generación de guiones, síntesis de voz (texto a voz) y composición dinámica de video.

### Recursos estáticos, código dinámico.

## 🚀 Características principales

- **Generación automatizada de guiones**: Utiliza la API de Google Gemini para generar diálogos atractivos.
- **TTS natural**: Utiliza Microsoft Edge TTS para la generación de voces realistas.
- **Visuales dinámicos**: 
  - **Animación de avatares 2D**: Intercambio de imágenes basado en texto (estados de inactividad vs. hablando).
  - **Subtítulos inteligentes**: Subtítulos sincronizados a nivel de oración que aparecen dinámicamente sobre los interlocutores.
  - **Distribución automática**: Posiciona los recursos de forma inteligente para videos verticales en formato 9:16.
- **Altamente configurable**: Controla fuentes, colores, posiciones, velocidades y fondos a través de `config.py`.

## 🛠️ Instalación

### Requisitos previos
1. **Python 3.10+**
2. **FFmpeg**: Necesario para el procesamiento de video.
   - Windows: `winget install ffmpeg`
3. **ImageMagick**: Necesario para el renderizado de texto.
   - [Descargar instalador](https://imagemagick.org/script/download.php#windows)
   - **Importante**: Durante la instalación, marca la opción "Install legacy utilities (e.g. convert)".

### Configuración
1. Clona el repositorio:
   ```bash
   git clone https://github.com/yourusername/video-automation-bot.git
   cd video-automation-bot
   ```
2. Instala las dependencias de Python:
   ```bash
   pip install -r requirements.txt
   ```
3. Configura tus variables de entorno:
   - Renombra `.env.example` a `.env`.
   - Agrega tu clave API de Google Gemini: `GEMINI_API_KEY=your_key_here`.

## 🏃 Uso

Genera un video proporcionando un tema:
```bash
python main.py --topic "The Fermi Paradox"
```
El video final se guardará en la carpeta `output/`.

## ⚙️ Configuración (`config.py`)

Puedes personalizar completamente el estilo del video en `config.py`:

| Configuración | Descripción |
| :--- | :--- |
| **Avatares** | |
| `AVATAR_1_POS` / `2_POS` | Coordenadas (x, y) para los avatares. |
| `AVATAR_WIDTH` | Ancho de los avatares en píxeles. |
| **Subtítulos** | |
| `CAPTION_SETTINGS` | Diccionario para la lógica de Fuente, Tamaño, Color y Posición. |
| `VOICE_RATE` | Velocidad de reproducción (ej., `"+10%"` para un habla más rápida). |
| `SCRIPT_WORD_COUNT` | Recuento objetivo de palabras (Predeterminado: 140). Reduce el tiempo total. |
| **Fondo** | |
| `BACKGROUND_SETTINGS` | Establece `"color": "#hex"` para color sólido o `None` para usar imágenes en `assets/backgrounds`. |

## 📂 Estructura del proyecto

```text
video-automation-bot/
├── assets/             # Imágenes y recursos locales
│   ├── backgrounds/    # Agrega archivos .png/.jpg aquí
│   ├── avatar_1/       # idle.png, talk.png
│   └── avatar_2/       # idle.png, talk.png
├── output/             # Videos generados
├── temp/               # Archivos intermedios de audio/guion
├── config.py           # Archivo de configuración central
├── main.py             # Punto de entrada
├── screenwriter.py     # Generación de guiones con IA Gemini
├── voice_synthesizer.py# Generación de audio con Edge-TTS
└── video_engine.py     # Composición de video con MoviePy
```

## 🧩 Arquitectura

1.  **Generación de guiones**: `screenwriter.py` solicita a Gemini que cree un guion de diálogo en formato JSON.
2.  **Síntesis de audio**: `voice_synthesizer.py` genera archivos de audio para cada línea utilizando Edge-TTS y captura **marcas de tiempo a nivel de oración**.
3.  **Composición de video**: `video_engine.py` ensambla el video:
    - Capa de fondo (Imagen o color hexadecimal).
    - Capa de avatar (Intercambia imágenes 'idle' vs 'talk' según el hablante activo).
    - Capa de subtítulos (Genera clips de texto sincronizados con los tiempos específicos de cada oración).
4.  **Renderizado**: La composición final se escribe en `.mp4` utilizando FFmpeg.
