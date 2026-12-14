# Carpeta para publicar

Contiene solo lo que necesita la web: `index.html` (minificado), `og-image.png` (vista previa al compartir) `LICENCIA.txt` y `lib/` (D3 y licencia).
Los scripts, los datos crudos y el LEEME del proyecto quedan fuera: no los subas al repo público.

Regenerar: `python scripts/armar_web.py` y después `node scripts/exportar_web.mjs` (necesita Node y
`npm i terser html-minifier-terser` una vez).

Tras regenerar, verificá que la página cargue `lib/d3-7.9.0.min.js`, conserve el aviso de reintento y apunte la imagen social a la URL pública de `og-image.png`. Si cambia el dominio, actualizá ambas etiquetas sociales.
