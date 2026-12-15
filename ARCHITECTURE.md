# Arquitectura · San Francisco · Radios censales 2022

## Entrada y datos

index.html es el resultado minificado de publicación. Integra datos e interfaz y carga D3 desde lib/. og-image.png sirve como vista previa.

## Componentes y dependencias

[LEEME_PUBLICAR.md](LEEME_PUBLICAR.md) describe cómo regenerar la web con Python y Node en el proyecto fuente. Los scripts y las bases crudas quedan fuera de esta distribución. Consultá [LICENCIA.txt](LICENCIA.txt).

## Verificación de extremo a extremo

Seleccioná el mismo radio desde el mapa y el listado. Compará su código y valor, quitá la selección y verificá la navegación por teclado.


## Pruebas de la actualización

Al regenerar, conservá lib/d3-7.9.0.min.js y su licencia. Comprobá la vista por radio y el ranking sin conexión a CDNs. La copia pública no contiene los scripts de origen.

[Volver al proyecto](README.md)

## Navegación móvil

El bloque de navegación al final del HTML usa pushState y popstate para cerrar una capa por vez mediante sus controles. Al cambiar esos controles, revisar los selectores de layers y probar el cierre manual y con Atrás.

## Control de publicación

Ejecutá `python3 tests/sitio.py` antes de integrar cambios. Verifica metadatos, dependencias locales, sintaxis JavaScript y los controles de datos disponibles. Si cambia la interfaz, renová `docs/vista.webp` desde la portada pública y revisá el teclado y el ancho móvil.
