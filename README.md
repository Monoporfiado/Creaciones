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

---

# Forja PBR — generador de texturas PBR sci‑fi

App de un solo archivo (`forja-pbr/index.html`) que genera materiales PBR procedurales de paneles de ciencia ficción, inspirados en esferas de material hard‑surface (gris/naranja, blanco con acentos verde/amarillo/rojo, mosaico crema, negro/rojo). Todas las texturas repiten sin costuras.

Abre `forja-pbr/index.html` en el navegador (no necesita build; carga three.js desde jsDelivr).

## Mapas generados
Albedo · Normal (OpenGL o DirectX) · Altura · Rugosidad · Metálico · Oclusión ambiental · Emisivo · ORM empaquetado (R=AO, G=rugosidad, B=metálico).

## Parámetros
- **Materiales**: 8 presets (Orbital gris, Módulo blanco, Mosaico crema, Ignición negra, Casco táctico, Corredor neón, Aleación desnuda, Carguero óxido).
- **Estructura**: módulos base, subdivisión, panel mínimo, variedad de escala, irregularidad, ancho/profundidad de junta, bisel, chaflanes, variación de altura, subpaneles.
- **Color**: base A/B, tres acentos, color de peligro, proporciones y variación de tono.
- **Detalles**: rejillas y lamas, chapa perforada, franjas de peligro, remaches, rotulación y calcos, líneas grabadas, luces emisivas.
- **Superficie**: rugosidad y su variación, metalicidad, desgaste de bordes (metal desnudo), suciedad, motas, arañazos, grano.
- **Relieve**: intensidad del normal, suavizado de altura, oclusión.

## Previsualización
Pedestal, esfera, cubo, plano, cilindro, toroide y cápsula; entornos Estudio / Hangar / Atardecer; repetición, exposición, desplazamiento, emisión; vista 3D de cada mapa por separado o vista 2D en mosaico 2×2 para comprobar costuras.

Exporta un .zip con todos los mapas a 512–4096 px más un JSON con los parámetros, o cada mapa suelto en PNG.

Atajos: `Espacio` nueva semilla · `R` aleatorizar · `E` exportar.
