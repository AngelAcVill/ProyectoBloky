# Robot Blocks (Proyecto Blocky)

Aplicación web basada en Google Blockly para programar un robot con ESP32 y MicroPython mediante bloques visuales.

## 1. Requisitos previos

1. **Navegador compatible con Web Serial**
   - Instala Google Chrome (https://www.google.com/chrome/) o Microsoft Edge (https://www.microsoft.com/edge).
   - La conexión por USB requiere un navegador basado en Chromium.

2. **Python 3** (para ejecutar un servidor local)
   - Descarga e instala: https://www.python.org/downloads/
   - En Windows, durante la instalación marca la opción **"Add Python to PATH"**.
   - Verifica la instalación en una terminal:
     ```bash
     python --version
     ```

3. **(Opcional) Driver USB del ESP32**
   - Si tu PC no reconoce la placa al conectarla, instala el driver del chip USB de tu ESP32 (por ejemplo, CP210x o CH340).
   - Al conectarla por USB, confirma que aparezca como puerto COM/serial en el sistema.

4. **(Opcional) Firmware MicroPython en el ESP32**
   - Si tu ESP32 no tiene MicroPython instalado, flashea primero el firmware de MicroPython para ESP32.

## 2. Descargar el proyecto

1. Descarga o clona este repositorio en tu equipo.
2. Asegúrate de tener la carpeta `www/` completa (debe incluir `index.html` y la carpeta `blockly/`).

## 3. Ejecutar la aplicación

1. Abre una terminal dentro de la carpeta `www/`.
2. Inicia un servidor local con Python:
   ```bash
   python -m http.server 8080
   ```
   - En Windows, si el comando anterior no funciona, usa:
     ```bash
     py -m http.server 8080
     ```
3. Abre Chrome o Edge y entra a:
   ```
   http://localhost:8080
   ```
4. Se cargará la interfaz de **Robot Blocks**.

## 4. Uso básico

1. Conecta el ESP32 al PC por USB.
2. En la app, haz clic en **"Conectar USB"**.
3. Selecciona el puerto serial del dispositivo y acepta.
4. Arma tu programa con bloques.
5. Presiona **"Cargar"** para guardar y ejecutar el código como `main.py` en el robot.
6. Usa **"Detener"** para interrumpir la ejecución.
7. Revisa los mensajes en el **Monitor Serial**.

## Notas

- No abras `index.html` con doble clic; usa siempre el servidor local (`http://localhost:8080`).
- Si el navegador no muestra el puerto USB, revisa el cable, el driver del ESP32 y que ningún otro programa esté usando el puerto.
- Para detener el servidor local, vuelve a la terminal y presiona `Ctrl + C`.
