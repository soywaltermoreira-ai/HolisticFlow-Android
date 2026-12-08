# HolisticFlow Android — Proyecto listo para compilar `HolisticFlow.apk`

Este paquete contiene la estructura corregida para generar el archivo instalable **`HolisticFlow.apk`** mediante GitHub Actions con **Capacitor 7** y **Java 21**.

## Correcciones aplicadas respecto al paquete anterior

1. **Estructura raíz limpia (sin carpeta envolvente):** Los archivos están directamente en la raíz del ZIP para que al subirlos al repositorio queden en `./package.json`, `./capacitor.config.ts`, `./www/index.html` y `./.github/workflows/build-apk.yml`.
2. **Compatibilidad Java 21 + Capacitor 7 (`7.4.3`):** Capacitor 7 utiliza Android Gradle Plugin 8.7+, que exige **JDK 21** (el workflow anterior usaba Java 17 y fallaba en Gradle con `Unsupported class file major version 65`).
3. **Configuración Capacitor 7 limpia:** Se actualizó `capacitor.config.ts` eliminando la propiedad obsoleta `bundledWebRuntime` y fijando `androidScheme: 'https'`.
4. **Nombre exacto del archivo generado:** El workflow renombra `app-debug.apk` a **`HolisticFlow.apk`** antes de empaquetar el artefacto `HolisticFlow-APK`.

## Cómo generar e instalar `HolisticFlow.apk`

1. Descomprimí este ZIP en tu computadora y subí **todos los archivos y carpetas internas** (incluida la carpeta oculta `.github/`) a la raíz de `https://github.com/soywaltermoreira-ai/HolisticFlow-Android`.
2. En GitHub, entrá a la pestaña **Actions**.
3. Seleccioná **Generar APK de HolisticFlow** y hacé clic en **Run workflow** (o se ejecutará automáticamente al hacer push a `main`).
4. Cuando finalice en verde, descargá el artefacto **HolisticFlow-APK**.
5. Descomprimí el artefacto descargado: adentro vas a encontrar exactamente **`HolisticFlow.apk`**.
6. Copiá `HolisticFlow.apk` a tu teléfono Android e instalalo.
