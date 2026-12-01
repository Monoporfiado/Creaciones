# Interface Lab — generador de interfaces sci‑fi

Web app de un solo archivo (`index.html`) que genera de forma procedural etiquetas y paneles de interfaz de ciencia ficción con estética técnica: "spec sheets", códigos de barras, QR, gráficas, tablas, reglas, cotas, íconos, kanji y textura de tinta impresa.

Abre `index.html` en el navegador (no necesita build).

## Parámetros
- **Composición**: tarjeta única u hoja/mosaico, formato (1:1, 4:5, 3:4, 16:9, 9:16), ancho de tarjeta, marco (esquinas, caja, ambos, ninguno), complejidad, columnas, altura de filas, separación, % de tarjetas con borde, marco de hoja, margen.
- **Paleta**: 16 presets + fondo / tinta / acento personalizados, inversión y % de uso del acento.
- **Tipografía**: fuente de títulos y de datos, peso, escala de texto y de títulos, mezcla de títulos mono.
- **Contenido**: presencia de kanji, frecuencia de pie de tarjeta, marcas y títulos propios, año.
- **Componentes**: activa o desactiva cada tipo de módulo.
- **Textura**: moteado de tinta, desgaste, grano de papel, trazo a mano, sangrado, resplandor, grosor de línea, líneas de escaneo, viñeta.

Exporta PNG a 1024, 2048 o 4096 px. Toda la configuración (incluida la semilla) vive en la URL, así que un enlace reproduce el resultado exacto.

Atajos: `Espacio` generar · `R` aleatorizar todo · `E` exportar.
