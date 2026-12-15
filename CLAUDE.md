# Contexto para Claude · San Francisco · Radios censales 2022

Mapa interactivo para explorar variables del Censo 2022 por radio censal en San Francisco, Córdoba.

En un proyecto de Claude Chat, consultá [AGENTS.md](AGENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md) y [CHANGELOG.md](CHANGELOG.md) junto con los archivos de la tarea. Si faltan cambios recientes, comprobá qué rama y archivos se sincronizaron.

Preservá los códigos de radio y la correspondencia entre geometría e indicadores. Para cambios de fondo, preferí regenerar desde los originales si están disponibles. Mantené separados los insumos y el sitio público.

Cuando propongas cambios desde el chat, distinguí el código sugerido de los cambios ya guardados en GitHub. Las tareas de [TODO.md](TODO.md) son propuestas.

## Control de publicación

Ejecutá `python3 tests/sitio.py` antes de integrar cambios. Verifica metadatos, dependencias locales, sintaxis JavaScript y los controles de datos disponibles. Si cambia la interfaz, renová `docs/vista.webp` desde la portada pública y revisá el teclado y el ancho móvil.
