# San Francisco · Radios censales 2022

[Abrir el proyecto](https://gsagarraga.github.io/mapa-sanfrancisco/) · [Más proyectos de Gonzalo Sagarraga](https://gsagarraga.github.io/)

Mapa interactivo para explorar variables del Censo 2022 por radio censal en San Francisco, Córdoba.

Seleccioná un radio, consultá su ficha y compará variables. En «Sobre los datos» encontrás información sobre el alcance del mapa.

## Vista local

Desde la raíz del repositorio, ejecutá `python -m http.server 8000 --bind 127.0.0.1` con Python 3 y abrí [la portada](http://127.0.0.1:8000/). En Windows también podés usar `py` en lugar de `python`. Algunos recursos externos pueden requerir conexión.

## Mantenimiento

- [Arquitectura y recorrido de los datos](ARCHITECTURE.md)
- [Guía de cambios y pruebas](AGENTS.md)
- [Contexto para Claude](CLAUDE.md)
- [Historial](CHANGELOG.md) y [tareas propuestas](TODO.md)


## Vista de escritorio

[![Vista de San Francisco · Radios censales 2022](docs/vista.webp)](https://gsagarraga.github.io/mapa-sanfrancisco/)

## Verificación local

Ejecutá `python3 tests/sitio.py` desde la raíz antes de publicar. Requiere Python 3 y Node.js.
