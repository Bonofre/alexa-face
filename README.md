# 🤖 Alexa Face · Asistente IoT con emociones y cámara de seguridad

![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?logo=micropython&logoColor=white)
![ESP8266/ESP32](https://img.shields.io/badge/ESP8266_/_ESP32-E7352C?logo=espressif&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

Una **cara animada con emociones** que vive en una pantalla OLED conectada a un microcontrolador, más una **cámara de seguridad** en Python que detecta movimiento, graba un clip, lo envía por correo y hace que la cara reaccione.

---

## 🎯 Objetivo

Proyecto de laboratorio para unir tres mundos: **hardware (IoT), visión por computador y redes**. Dos programas que corren en equipos distintos se comunican por WiFi y reaccionan a lo que pasa en la casa.

## 🏗️ Cómo se conecta todo

```mermaid
flowchart LR
    CAM[📷 Cámara] --> PY[camara_seguridad.py<br/>OpenCV en el PC]
    PY -->|movimiento detectado| CLIP[Graba un clip]
    CLIP -->|SMTP| MAIL[📧 Correo con el video]
    PY -->|HTTP POST /estado| ESP[ESP8266 / ESP32<br/>main.py · MicroPython]
    ESP --> OLED[🖥️ Pantalla OLED<br/>128×64]
    WEB[🌐 Navegador] -->|botones| ESP
```

## ✨ Funcionalidades

### La cara (`main.py`, MicroPython)
- Dibuja ojos y boca en una pantalla **OLED SSD1306 de 128×64** por I2C.
- **8 emociones**: `idle`, `feliz`, `triste`, `enojado`, `sorprendido`, `aburrido`, `pensando` y `hablando`.
- **Vida propia**: parpadea, mira a los lados y bosteza al azar.
- Levanta un **mini servidor web**: desde el navegador, o con un `POST /<emoción>`, se le cambia el estado.

### La cámara (`camara_seguridad.py`, Python)
- **Detecta movimiento** comparando cuadros consecutivos con OpenCV.
- **Graba un clip** del evento y lo **envía por correo** como adjunto.
- **Avisa al ESP** para que la cara cambie de expresión.
- Se apaga de forma ordenada (manejo de señales) y deja registro de cada evento.

## 🔧 Hardware

- ESP8266 o ESP32 con MicroPython
- Pantalla OLED SSD1306 128×64 (I2C: SCL → GPIO5, SDA → GPIO4)
- Cualquier cámara USB o webcam para el PC

## 🚀 Puesta en marcha

```bash
cp config.example.py config.py   # WiFi del ESP
cp .env.example .env             # correo y cámara
```

Variables de `.env`: `SMTP_USER`, `SMTP_PASS`, `EMAIL_TO`, `CAMERA_SOURCE`, `ESP_IP`.

1. Copiar `main.py`, `config.py` y la librería `ssd1306.py` al ESP (con Thonny o `mpremote`).
2. En el PC:
   ```bash
   pip install opencv-python
   python camara_seguridad.py
   ```

---
Desarrollado por **Brayan Onofre Calle** · [Portafolio](https://bonofreproyectos.cl)
