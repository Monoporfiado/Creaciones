# EstudioStudio — constructor de HDRI de estudio

Web app de un solo archivo (`index.html`) para montar entornos HDRI de estudio fotográfico con luces, modificadores, gradientes y sinfines, y exportarlos como mapas equirectangulares de alto rango dinámico, hasta **EXR de 32 bits a 18K (18432 × 9216)**.

Abre `index.html` en un navegador con WebGL2 (Chrome, Edge, Firefox o Safari recientes). No necesita build ni servidor.

## Elementos
| Elemento | Qué es |
|---|---|
| Softbox, Strip | Paneles rectangulares con esquinas redondeadas, caída hacia los bordes y punto caliente |
| Octabox | Polígono regular (lados configurables, 0 = círculo) |
| Paraguas | Disco con varillas y punto caliente central |
| Ring light | Anillo con radio interior configurable |
| Panel LED | Panel con rejilla de LEDs |
| Ventana | Rectángulo con montantes y degradado (luz natural) |
| Puntual | Fuente pequeña muy intensa con halo |
| Degradado radial | Brillo suave alrededor de una dirección (cúpulas, rebotes) |
| Banda horizonte | Banda de luz en una elevación, con extensión en acimut |
| Bandera negra, Rebotador | Superficies opacas («sobre») que tapan o rellenan lo que hay detrás |

Cada elemento tiene posición (acimut, elevación, giro), tamaño real (ancho y alto en metros y distancia, de los que sale el tamaño angular), intensidad en EV, color por temperatura (K) o RGB, opacidad y modo de mezcla (suma, sobre, multiplicar). El orden de la lista es el orden de dibujo.

**Fondo**: color sólido, degradado cenit/horizonte/suelo, o **sinfín** (ciclorama con suelo, curva y pared reales: altura de cámara, distancia a la pared, radio de la curva, altura, abertura en grados, caídas de luz y color del estudio fuera del papel).

## Vista
- **Equirect** (el mapa completo) e **Interior 3D** (mira alrededor arrastrando; rueda = FOV).
- Tono **Filmic**, **Lineal** o **Falso color** por EV respecto al gris 18%.
- **Esferas** de referencia (cromada, gris brillante y difusa), vistas desde la cámara de la vista 3D.
- Sonda: valores RGB lineales bajo el cursor.
- Convención: acimut 0° = fondo (centro de la imagen, lo que ve la cámara); ±180° = detrás de la cámara.

## Exportación
| Formato | Detalle |
|---|---|
| OpenEXR 32 bits float | Canales RGB (o RGBA), compresión ZIP o sin compresión |
| OpenEXR 16 bits half | Igual, en media precisión |
| Radiance .hdr | RGBE con RLE |
| PNG 16 / 8 bits, JPG | Con el tono y la exposición de la vista (sRGB) |

Resoluciones de 1K a 18K, o un ancho a medida (hasta 32768 px). El render se hace en la GPU por mosaicos con antialias de 1×, 4× o 9× y el archivo se escribe por bloques de líneas, así que los 18K a 32 bits no necesitan tener toda la imagen en memoria. En navegadores con File System Access (Chrome/Edge), la app pregunta dónde guardar y escribe directo a disco.

Los ajustes **Global** (intensidad, rotación, saturación) se aplican al archivo exportado; la exposición de vista sólo a la previsualización y a PNG/JPG.

## Atajos
`Ctrl Z` / `Ctrl Shift Z` deshacer/rehacer · `Supr` borrar · `D` duplicar · `H` ocultar · `Esc` deseleccionar · doble clic en la vista: mover ahí el elemento seleccionado · `Shift`+arrastrar: mover el seleccionado en la vista 3D.

La escena se guarda sola en el navegador y se puede guardar o abrir como `.json`.
