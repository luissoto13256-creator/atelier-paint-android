# Atelier Paint — Android Studio Edition (Material Design 3)

Aplicación nativa de ilustración digital para **Android 8.0+ (`minSdk 26`)** desarrollada en **Kotlin + Jetpack Compose + Material Design 3**.

## Características principales
- **Motor de trazos**: Interpolación Catmull-Rom, estabilizador en tiempo real, dinámica por velocidad y presión, 12 pinceles de estudio y creación de pinceles propios.
- **Lector QR de ibisPaint (`IPBZ`)**: Importa códigos QR de ibisPaint desde tu galería o pegando Base64 usando ZXing offline + decodificador binario `IPBZ`.
- **Capas profesionales**: Reordenar, duplicar, fusionar hacia abajo, bloqueo alfa, opacidad y modos de fusión.
- **Herramientas y guías**: Pincel, borrador, relleno por inundación con tolerancia, cuentagotas, líneas, rectángulos, círculos, simetría vertical/horizontal/cuádruple/radial y cuadrícula de tercios.
- **Filtros dinámicos con vista previa**: Brillo, contraste, saturación, matiz, desenfoque, enfoque, aberración cromática, sepia, monocromo e inversión.
- **Galería y Timelapse**: Guardado local completo por capas, importación de fotos desde galería, exportación PNG y reproductor timelapse con control de velocidad y barra de progreso.

## Compilar APK en GitHub Actions (sin PC)
1. Descomprime este proyecto y súbelo a tu repositorio en GitHub.
2. Ve a **Actions → Build Atelier Paint APK** y ejecuta el workflow.
3. Descarga **`AtelierPaint-Material3-v2-APK`** en **Artifacts**.
