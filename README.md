# Vox Guardian · descargas

Versiones del firmware y de la app Android de **Vox Guardian**, una alarma de voz para vehículos basada en ESP32.

Este repositorio contiene solo los archivos compilados: el firmware que la app instala en la alarma y el APK de la app (demo). No incluye el código fuente.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `latest.json` | Datos de la última versión: número, novedades, tamaño, huella SHA-256 y firma |
| `bin/` | Firmware compilado de cada versión |
| `app/` | Última versión de la app (APK) y sus datos en `app.json` |

## Cómo se instala y se actualiza la app

- **Primera vez:** descarga el `.apk` de la carpeta `app/` en un teléfono Android y ábrelo. Android pedirá permiso para instalar apps del navegador.
- **Después:** en la app, **Ajustes → Actualizaciones → App**. La app descarga la versión nueva y Android pide confirmar. Los datos se conservan.

## Cómo se actualiza la alarma

1. En la app, abre **Ajustes → Actualizaciones** y toca **Buscar actualizaciones**.
2. Descarga la versión nueva.
3. Conéctate a la alarma por Bluetooth o Wi-Fi y toca **Instalar en el equipo**.

La alarma debe estar desarmada. Se reinicia sola al terminar y conserva los sonidos, los ajustes y la vinculación.

## Seguridad

- Cada versión está firmada. La alarma rechaza cualquier archivo sin la firma de Vox Guardian.
- La alarma no acepta versiones más antiguas que la instalada.
- Si una versión nueva falla al arrancar, la alarma vuelve sola a la anterior.

Los archivos son para el modelo **VG-100** (ESP32). La primera instalación y las versiones anteriores a la 0.12.0 se graban por USB.
