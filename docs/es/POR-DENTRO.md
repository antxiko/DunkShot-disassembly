# Por dentro

## Empezar

Hace falta Python 3, GNU make, [Pasmo](https://pasmo.speccy.org/) y tu propia
imagen del cartucho como `dunkshot.rom` en la raíz del repositorio (32.768
bytes; `make comprueba` verifica el sha256). La ROM no se distribuye.

    make            # listado, reensamblado, controles y tests
    make imagenes   # las imágenes de la web, desde la ROM
    make web        # la web bilingüe en docs/
    make parche     # el parche MSX2: work/dunkshot_msx2.rom y parche/dunkshot_msx2.ips

`make` genera `src/dunkshot.asm` desde el binario y las notas
(`src/dunkshot.notes`), lo reensambla con Pasmo y comprueba que sale la ROM
exacta; después pasa los controles que el reensamblado no cubre: que ningún
dato se lea como código, que ningún punto de entrada caiga en una zona de
datos y que no quede un byte sin asignar.

### Las herramientas

- `tools/z80trace.py` y `tools/mkasm.py`: el trazador y el generador del
  listado. Los puntos de entrada que el trazado no deduce (el gancho de la
  interrupción, los ocho `jp` de 0xB985 y el código huérfano) están en
  `src/dunkshot.entries`, cada uno con su motivo.
- `tools/graficos.py`: los cuatro descompresores del cartucho y el dibujo de
  patrones y sprites. `tools/pantallas.py` monta cada pantalla en una VRAM;
  `tools/coteja.py` la compara con un volcado de openMSX; `tools/imagenes.py`
  genera la galería.
- `tools/sonido.py` recorre las trece piezas como las lee el motor.
- `tools/lanza_vuelca.sh` y `tools/omsx_vuelca.tcl`: un openMSX que pulsa teclas
  en los instantes que se le dicen y vuelca VRAM, RAM y registros.
- `tools/parche_msx2.py` genera el parche MSX2 y `tools/omsx_parpadeo.tcl`
  con `tools/lanza_parpadeo.sh` mide el parpadeo, cuadro a cuadro ([El
  parche MSX2](EL-PARCHE-MSX2.html)).
- `tools/densidad.py`, `tools/huecos.py`, `tools/margen.py` y
  `tools/sin_bautizar.py`: la medida de los comentarios.

### Las notas

El listado no se edita a mano: cada comentario es una directiva del fichero
de notas anclada a una dirección (`C 0x5F33 texto`), cada rutina con nombre
una `L`, y cada bloque de datos una `D` con su medida. `make listado` las
aplica y `tools/valida_c.py` avisa si alguna cae a media instrucción o está
repetida.

## El cartucho

32 KB sin mapeador en las páginas 1 y 2 (0x4000-0xBFFF), cabecera `AB` con
INIT en `0x4010` y los otros tres punteros a cero. INIT activa la ranura en la
página 2, engancha H.TIMI a `0x606E` y entra en el bucle de `0x4044`.

### Qué hay dentro

| rango | qué es |
|---|---|
| 0x4010-0x8ED4 | código (20.642 bytes en total, con el tramo final) |
| 0x8ED5-0x8F7D | el sonido: 64 periodos, el mezclador, 13 punteros y 13 prioridades |
| 0x8F7E-0x9664 | las piezas de sonido y sus frases compartidas |
| 0x9665-0x9724 | la red y el balón, seis patrones de sprite |
| 0x9725-0xA38D | 196 patrones de sprite de los jugadores, comprimidos |
| 0xA38E-0xA74D | las poses: 40 colocaciones y 160 poses |
| 0xA74E-0xABA7 | los 250 patrones de la pista, los menús y la fuente |
| 0xABA8-0xAEBF | tres tablas de color, una por pista |
| 0xAEC0-0xB967 | colores, jugadas, tablas de nombres, el logotipo y el mapa de la pista |
| 0xB968-0xBFD3 | código: mandos, despachador y la inteligencia de la máquina |
| 0xBFD4-0xBFFF | 44 bytes a 0xFF |

Y repartidas por el código, las tablas pequeñas: los textos (`0x7C55`), los
rótulos de falta (`0x796F`), las parejas de aspecto (`0x80E4`), las posiciones
del saque (`0x5255`), las direcciones (`0x693D`, `0xBA7B`) y los compañeros
(`0xBF1E`).

![Los 250 patrones de la pista](../imagenes/tiles.png)

### Cuatro compresores

- **0x52CF**, el general: cabecera de máscara y valor; una ficha de control
  repite el byte siguiente o copia ocho bytes de lo ya escrito (un
  diccionario sobre el propio destino, con los bits dados la vuelta si se
  pide). Sprites, pista, logotipo, jugadas.
- **0x5331**, solo repeticiones: tablas de nombres, el marcador y el mapa de la
  pista.
- **0x535B**: una marca y `marca valor cuenta`. Los colores de 0x2100.
- **0x5373**: parejas de bytes repetidas. Las tres tablas de color.

Cada bloque acaba justo donde empieza el siguiente y mide lo que el código
copia después; lo comprueban los tests.

### La VRAM

SCREEN 2 tal como la deja INIGRP: patrones en 0x0000 (los 250 de la pista en
los tres tercios y el logotipo en 0xB0-0xFF), nombres en 0x1800, atributos de
sprite en 0x1B00 y 0x1F00, colores en 0x2000 (la tabla de la pista elegida en
los tres tercios, con 0xAEC0 encima en 0x2100) y patrones de sprite en 0x3800:
cada jugador tiene cuatro en 0x3800 + n × 128 que `0x5FD1` copia desde la RAM
cuando cambia de pose; la red en 0x3B00 y el balón, la sombra y la flecha en
0x3B60.

![Los 80 patrones del logotipo](../imagenes/tiles_logo.png)

### La RAM

Seis registros de jugador de 0x30 bytes en 0xE500 (`0x4DBF` los indexa; +1 es
la Y, la profundidad, y +3 la X a lo largo de la pista con signo desde el
centro), el balón en 0xE620, la sombra de los atributos de sprite en 0xE650,
los dos equipos en 0xE851 y 0xE93D, las jugadas en 0xEA89, las variables del
sonido en 0xEFE1-0xEFE8 y la columna de la ventana en 0xE830. En 0xC000-0xC2FF
están las tablas de perspectiva que `0x5A58` monta al arrancar el partido, y
0xC400 es el búfer donde se descomprime todo.

### La cinta

Un equipo se graba como un bloque BSAVE: la BIOS de casete escribe diez 0xD0 y
un nombre de seis letras (las tres del equipo y tres 0x7F), después las
direcciones de inicio, fin y ejecución y los 0xEC bytes del equipo
(`0x8C33`). La carga (`0x8C71`) busca una cabecera cuyo nombre acabe en esos
tres 0x7F y VERIFY (`0x8C87`) compara byte a byte.

![LOAD DATA sin cinta](../imagenes/cinta.png)

## El código

### El arranque y el bucle

INIT (`0x4010`) pone la pila en 0xF200, activa la ranura en la página 2,
engancha la interrupción de cuadro a `0x606E` y arranca: `0x5189` limpia la
RAM, `0x501F` pone SCREEN 2 y carga patrones, sprites y colores, `0x7322` deja
los equipos ABC y DEF, y el bucle de `0x4044` encadena título (`0x839C`),
espera (`0x8B28`), menú (`0x83BA`), SET-UP (`0x812F`) y partido. La
interrupción lleva el giro de los jugadores, las caídas, la red y los botones
(`0x60A0`-`0x62E3`).

### Los sprites y el parpadeo

Cada cuadro, `0x5C40` calcula los cuatro sprites de cada jugador: a la
posición de los pies le resta los desplazamientos de la pose (`0xA38E`) y
ajusta la altura con las curvas de perspectiva de `0xB59E` y `0xB61E`
(`0x5DE4`, `0x5DAF`). Como el TMS9918 no pinta más de cuatro sprites por
línea, `0x5E1B` ordena los siete grupos (seis jugadores y los fijos) por
profundidad, el más cercano primero, `0x5C0B` monta sus atributos en ese
orden, `0x5BAB` los copia al revés en otro búfer y los dos van a las dos
tablas de atributos (0x1B00, 0x1F00); `0x5B77` cambia cada cuadro el bit 2
del registro 5 para enseñar una u otra: un cuadro van delante los cercanos y
al siguiente los lejanos. Es lo que hace que los
jugadores parpadeen cuando se juntan. En un MSX2 el V9938 pinta ocho por
línea: [El parche MSX2](EL-PARCHE-MSX2.html) lleva el juego ahí, medido antes y
después.

![Las 160 poses](../imagenes/poses.png)

### La ventana sobre la pista

El mapa de 56 × 24 está en RAM (0xC400, descomprimido por `0x5F8D`). `0x5F33`
copia a la tabla de nombres las 24 filas de 32 bytes que empiezan en la
columna de 0xE830, con `0x5B07` (SETWRT y `outi`); `0x5E7C` decide cuándo
moverla. No hay desplazamiento fino: la pantalla salta de columna en columna.

### Dibujar en la VRAM

Tres rutinas lo hacen todo: `0x5B07` escribe BC bytes de HL en DE, `0x5B50`
rellena BC bytes con A y `0x5AF7` escribe un byte en HL. Encima van `0x7C1B`
(una cadena acabada en cero), `0x7C29` (B filas de C caracteres), `0x7FC1`
(un cuadro con los patrones 0xF5-0xF7 y 0x62-0x67) y los impresores de
números de `0x7ACF`, `0x7ADA` y `0x7AA7`, que dejan en blanco los ceros de la
izquierda contando en C los dígitos ya escritos.

### El selector de menús

`0x8AC9` recibe la posición del cursor, el número de opciones y el patrón de
la bola (0x6F); lee con CHGET, sube y baja con 0x1E y 0x1F y devuelve
cualquier otra tecla. La opción elegida vive en 0xEFCD, cuyo bit 7 dice si se
trata del equipo de la derecha.

### La máquina

Con el balón, `0xBB14` lleva al jugador por cinco estados (0xF009): elegir un
punto hacia la canasta con seno y coseno de las tablas de 0xC000, correr a
él, encararla, ir al punto de tiro y tirar, robar o pasar según el azar y las
habilidades +0x1D y +0x1E. Sin el balón, `0xBD61` (0xF00A) va a por el que lo
lleva, lo marca o se queda, y `0x76AE` mide la zona del tiro. Las jugadas de
0xEA89 dan a cada jugador un guion de puntos a los que ir.

### El sonido

`0x8D42` arranca la pieza A si su prioridad (`0x8F71`) no es menor que la que
suena; `0x8D8B` corre cada cuadro y `0x8DB2` interpreta: 0x40-0xFF nota (canal
en los dos bits altos, índice en la tabla de 64 periodos), 0x20-0x25
mezclador, 0x26-0x2F registro, 0x33 salto, 0x34/0x35 llamada y vuelta con pila
propia en IX, 0x36/0x37 bucle, 0x38-0x3B volumen relativo, 0x3D silencio,
0x00-0x1F espera; una espera de cero acaba la pieza. Trece piezas, diez
distintas: la música es la 1 (y la 8, el mismo puntero) y la 4, la 5 y la 6
son la misma con tres prioridades.

### El azar

El registro R del Z80 (`0x50E9`, `0x6F53`, `0x6F76`): un bit o un byte, según
haga falta.

### Lo que no corre nadie

Diecisiete trozos de código sin llamadas, declarados en
`src/dunkshot.entries` con su motivo: entradas alternativas (`0x59BA`,
`0x59E8`, `0x5AFD`), rutinas sueltas (`0x441D` niega HL, `0x6F76` da 1 o 2 al
azar, `0x8D3B` espera a que acabe el sonido), un contador de cinco cifras
(`0x7AAE`) y `0x8B3C`, que escribe un cero en 0x785B, que es ROM: un resto de
cuando el programa se probaba en RAM.

## En el emulador

Los cotejos se hicieron con openMSX y la máquina C-BIOS_MSX1_JP. El guion
`tools/omsx_vuelca.tcl` pulsa las teclas que se le dicen en los segundos que
se le dicen y vuelca la VRAM entera, la RAM de 0xC000 en adelante y los
registros del VDP; `tools/lanza_vuelca.sh` lo lanza:

    sh tools/lanza_vuelca.sh work/v_titulo "6 12"
    sh tools/lanza_vuelca.sh work/v_partido2 "16 20 25 30 45" "4 8 0x01 8 8 0x01 12 8 0x01"
    sh tools/lanza_vuelca.sh work/v_menus "12 19 26" "4 8 0x01 7 8 0x40 9 8 0x01 14 8 0x40 16 8 0x01"

Las teclas van como `segundo fila máscara` de la matriz del teclado: espacio
es la fila 8 con 0x01 y abajo la fila 8 con 0x40. Espacio en los segundos 4,
8 y 12 lleva del título al menú, de ahí a SET-UP y de ahí al partido.

Después, `tools/coteja.py` compara la VRAM montada con el volcado: la tabla de
nombres y, de cada tercio, el patrón y el color de los tiles que se usan. Lo
que queda en la VRAM de pantallas anteriores y no se usa no cuenta.

    python3 tools/coteja.py work/partido_12.vram work/v_partido2/t020.vram work/v_partido2/t020.regs

### Lo cotejado

A 0 diferencias: el título (dos volcados), el primer menú, SET-UP, la ficha de
equipo, LOAD DATA con SURE? y con ERROR!, y el partido al saque (dos volcados,
con la ventana en la columna 12). Y los 24 sprites de los seis jugadores en
esos dos volcados: pose, patrones, colores y la posición de los pies que se
deduce de los cuatro desplazamientos.

![El título](../imagenes/titulo.png)

Los volcados no viajan con el repositorio; lo que viaja es el sha256 de cada
VRAM montada (`tests/test_juego.py`), para que un cambio en los descompresores
o en el montaje salte en los tests.
