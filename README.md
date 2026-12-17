# Robot Blocks (Proyecto Blocky)

Aplicación de escritorio (Tauri + Google Blockly) para programar un robot con ESP32 y MicroPython mediante bloques visuales.

## 1. Requisitos previos (descargas necesarias)

Antes de instalar, descarga e instala lo siguiente:

1. **Node.js (LTS)** (incluye `npm`)
   - Descarga: https://nodejs.org/
   - Verifica la instalación:
     ```bash
     node -v
     npm -v
     ```

2. **Rust + Cargo** (requerido por Tauri)
   - Descarga (rustup): https://rustup.rs/
   - Verifica la instalación:
     ```bash
     rustc --version
     cargo --version
     ```

3. **Requisitos del sistema para Tauri v2** (según tu sistema operativo)
   - Guía oficial: https://v2.tauri.app/start/prerequisites/
   - **Windows:** Microsoft Visual Studio C++ Build Tools (carga de trabajo "Desarrollo para el escritorio con C++") y WebView2 Runtime (normalmente ya viene instalado en Windows 10/11).
   - **macOS:** Xcode Command Line Tools (`xcode-select --install`).
   - **Linux:** dependencias webkit2gtk y librerías de desarrollo indicadas en la guía oficial.

4. **Navegador compatible con Web Serial** (para conectar el ESP32 por USB)
   - Google Chrome o Microsoft Edge (recomendado).
   - Nota: Web Serial funciona en navegadores basados en Chromium.

5. **(Opcional, para el robot físico) Driver USB del ESP32**
   - Según tu placa, instala el driver correspondiente (por ejemplo CP210x o CH340).
   - Conecta el ESP32 por USB y confirma que el sistema lo reconozca como puerto COM/serial.

6. **(Opcional) Firmware MicroPython en el ESP32**
   - Si tu ESP32 no tiene MicroPython, flashea el firmware antes de usar la app.
   - En la carpeta `Microphyton/` del proyecto se incluye una imagen de firmware (`.bin`) como referencia.

## 2. Instalación del proyecto

1. Descarga o clona este proyecto en tu equipo.
2. Abre una terminal en la **carpeta raíz** del proyecto (la que contiene `package.json` y `src-tauri/`).
3. Instala las dependencias:
   ```bash
   npm install
   ```

## 3. Ejecutar la aplicación (modo desarrollo)

1. En la misma terminal (carpeta raíz del proyecto), ejecuta:
   ```bash
   npx tauri dev
   ```
2. La primera ejecución puede tardar varios minutos porque se compilan las dependencias de Rust.
3. Al finalizar, se abrirá la ventana de la aplicación **Robot Blocks**.

## 4. Generar el ejecutable/instalador

1. En la carpeta raíz del proyecto, ejecuta:
   ```bash
   npx tauri build
   ```
2. Los instaladores/ejecutables generados se guardan en:
   - `src-tauri/target/release/bundle/`

## 5. Uso básico dentro de la app

1. Conecta el ESP32 al PC por USB.
2. Abre la app y haz clic en **"Conectar USB"**.
3. Selecciona el puerto serial del dispositivo.
4. Arma tu programa con bloques.
5. Presiona **"Cargar"** para guardar y ejecutar el código como `main.py` en el robot.
6. Usa **"Detener"** para interrumpir la ejecución (Ctrl+C).
7. Revisa mensajes en el **Monitor Serial**.

## Notas

- Si `npx tauri dev` falla, revisa primero la guía de prerrequisitos de Tauri: https://v2.tauri.app/start/prerequisites/
- Asegúrate de ejecutar los comandos desde la carpeta raíz del proyecto (no desde `www/`).
