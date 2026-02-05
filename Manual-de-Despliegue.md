# Guía de Despliegue - Paco Bar

Este documento detalla los pasos necesarios para compilar y desplegar la aplicación **Paco Bar** en entornos de producción: Web, Android e iOS.

> **Nota Importante:** Antes de generar cualquier versión de producción, recuerda incrementar el número de versión en el archivo `pubspec.yaml` (ej: `version: 1.0.1+2`).

---

## 1. Requisitos Previos

Antes de iniciar cualquier despliegue, asegúrate de tener instalado y configurado:
* **Flutter SDK** (compatible con la versión del proyecto).
* **Git** instalado y el repositorio actualizado.
* Cuentas activas en las plataformas de destino (Vercel, Google Play Console, Apple Developer Program).

---

## 2. Despliegue en Web (Vercel)

Vercel es la plataforma elegida para alojar la versión web por su rapidez e integración con GitHub.

### Pasos:

1.  **Preparar el proyecto:**
    Asegúrate de que el soporte web está habilitado en tu terminal:
    ```bash
    flutter config --enable-web
    ```

2.  **Conectar con GitHub:**
    * Entra en [Vercel Dashboard](https://vercel.com/dashboard).
    * Haz clic en **"Add New..."** > **"Project"**.
    * Importa el repositorio de `paco_bar` desde tu cuenta de GitHub.

    <img width="600" alt="vercel_import" src="https://github.com/user-attachments/assets/879759f8-8258-4ef9-b074-b3a8a14ebaf7" />

3.  **Configurar el Build:**
    En la configuración del proyecto en Vercel ("Build & Development Settings"), establece los siguientes comandos para anular la detección automática si falla:
    * **Framework Preset:** Other
    * **Build Command:** `flutter build web --release`
    * **Output Directory:** `build/web`

4.  **Desplegar:**
    Haz clic en **Deploy**. Vercel compilará la aplicación y generará una URL pública (ej: `paco-bar.vercel.app`) accesible mundialmente.

---

## 3. Despliegue en Android (Google Play Store)

Para subir la app a la tienda de Google, generaremos un archivo `.aab` (Android App Bundle) firmado digitalmente.

### Pasos:

1.  **Firmado de la aplicación:**
    Genera un archivo keystore si no tienes uno (ejecutar en terminal):
    ```bash
    keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
    ```

2.  **Configurar credenciales:**
    Crea el archivo `android/key.properties` (si no existe) y añade lo siguiente:
    ```properties
    storePassword=<tu_password_del_store>
    keyPassword=<tu_password_de_la_llave>
    keyAlias=upload
    storeFile=../upload-keystore.jks
    ```
    > **SEGURIDAD:** Hay que asegurarse que tanto el archivo `.jks` como el `key.properties` están incluidos en tu `.gitignore`. **Nunca subas claves privadas al repositorio.**

3.  **Compilación:**
    Ejecuta el comando para crear el paquete optimizado:
    ```bash
    flutter build appbundle
    ```
    El archivo resultante se generará en: `build/app/outputs/bundle/release/app-release.aab`.

4.  **Google Play Console:**
    * Accede a [Google Play Console](https://play.google.com/console).
    * Ve a **Producción** > **Crear nueva versión**.
    * Sube el archivo `.aab` generado.
    * Completa la ficha de la tienda y envía a revisión.

---

## 4. Despliegue en iOS (Apple App Store)

*Nota: Este proceso requiere obligatoriamente un ordenador Mac con macOS y Xcode instalado.*

### Pasos:

1.  **Configuración en Xcode:**
    * Abre el archivo `ios/Runner.xcworkspace` en Xcode.
    * En la pestaña **Signing & Capabilities**, selecciona tu **Team** de desarrollador.
    * Verifica que el "Bundle Identifier" es único y coincide con el registrado en Apple Developer.

2.  **Compilación del archivo IPA:**
    En la terminal de tu Mac, ejecuta:
    ```bash
    flutter build ipa
    ```
    Esto generará un archivo `.xcarchive` listo para validación.

3.  **Subida a App Store Connect:**
    * Abre Xcode y ve al menú **Product** > **Archive**.
    * Una vez terminado el proceso, se abrirá la ventana "Organizer".
    * Selecciona la última versión y haz clic en **"Distribute App"**.
    * Selecciona **App Store Connect** > **Upload** y sigue el asistente.

4.  **Publicación:**
    * Entra en [App Store Connect](https://appstoreconnect.apple.com/).
    * Selecciona la "Build" que acabas de subir.
    * Rellena los metadatos (textos, capturas, precios) y envía la app para "Review".


## 5. Despliegue en Web (Firebase Hosting)

Como alternativa, podemos desplegar la versión web en la infraestructura de Google mediante Firebase Hosting.

### Requisitos previos:
* Tener **Node.js** instalado.
* Tener una cuenta de Google activa.

### Pasos:

1.  **Instalar Firebase CLI:**
    Si no tienes las herramientas de Firebase instaladas, abre una terminal y ejecuta:
    ```bash
    npm install -g firebase-tools
    ```
    Una vez instalado, inicia sesión con tu cuenta de Google:
    ```bash
    firebase login
    ```

2.  **Inicializar el proyecto:**
    En la raíz de tu proyecto `paco_bar`, ejecuta:
    ```bash
    firebase init hosting
    ```
    Responde a las preguntas de configuración de la siguiente manera:
    * **Project:** Selecciona "Use an existing project" (si ya creaste uno en la consola) o "Create a new project".
    * **Public directory:** Escribe `build/web` (Importante: esta es la ruta donde Flutter genera los archivos).
    * **Configure as a single-page app (rewrite all urls to /index.html)?** Escribe **Yes** (y).
    * **Set up automatic builds and deploys with GitHub?** Opcional (N/n por ahora).
    * **File build/web/index.html already exists. Overwrite?** Escribe **No** (n) para no borrar el archivo de Flutter.

3.  **Compilar la aplicación:**
    Genera la versión de producción de Flutter:
    ```bash
    flutter build web --release
    ```

4.  **Desplegar:**
    Sube los archivos a los servidores de Google:
    ```bash
    firebase deploy
    ```
    Al finalizar, la terminal te mostrará la **Hosting URL** donde tu aplicación está activa.