# Device Libs Android POI 📊

Librería de lógica centralizada para el manejo y procesamiento de archivos Excel en los dispositivos de Century Cloud. Esta librería actúa como un wrapper profesional de los binarios modificados de Apache POI para entornos móviles, permitiendo un control de versiones preciso, desacoplado y 100% remoto.

## 🚀 Instalación rápida

### 1. Agregar JitPack a settings.gradle

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url "[https://jitpack.io](https://jitpack.io)" }
    }
}
```


### 2. Agregar las dependencias en build.gradle
Para evitar errores de duplicación de clases (Duplicate class) y la falta de soporte nativo de XML en runtime dentro de Android, se deben declarar ambos artefactos remotos en el bloque de dependencias:

```groovy
dependencies {
    // Motor base de Apache POI optimizado para Android
    implementation 'com.github.CENTURYCLOUD:device-libs-android-poi:poi-android-core:POI-LIBS-V1'
    
    // Esquemas OOXML necesarios para la lectura/escritura de formatos .xlsx
    implementation 'com.github.CENTURYCLOUD:device-libs-android-poi:poi-android-schemas:POI-LIBS-V1'
}
```


## 📌 Control de Versiones
Para mantener un orden estricto y cumplir con los estándares de arquitectura del proyecto, utilizamos identificadores de versión basados en etiquetas de distribución remota. En el ejemplo anterior, utilizamos la versión estable POI-LIBS-V1.

## 📜 Changelog (Historial de Cambios)
[POI-LIBS-V1] - 2026-07-02
Librerías Integradas: poi-3.12-android-a.jar y poi-ooxml-schemas-3.12-20150511-a.jar.

Compatibilidad: Módulo de carga de ítems (LoadItemsViewModel) y generación de reportes bajo Java 1.8 / Android SDK.

Cambios: Primera versión oficial migrada y publicada mediante la arquitectura multi-publicación de Maven en JitPack. Soluciona de raíz los conflictos de xmlbeans y XMLEventFactory en tiempo de ejecución.


