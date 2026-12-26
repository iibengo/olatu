# Olatu 🌊

*Olatu* es «ola» en euskera. Es un juego de navegador de un minuto: corres 262 metros por la carretera de la costa, entre Getaria y Zarautz, con una ola gigante detrás, y tienes que llegar al túnel antes de que te pille.

**▶ [Jugar en cafeandcode.com/olatu](https://cafeandcode.com/olatu)** (móvil u ordenador, sin instalar nada)

| Salida | Con un gel | El agujero | El túnel |
|---|---|---|---|
| ![Salida](capturas/salida.jpg) | ![Gel](capturas/gel.jpg) | ![Salto](capturas/salto.jpg) | ![Túnel](capturas/tunel.jpg) |

> Aquí está el informe de cómo se hizo. El código y los modelos 3D no están publicados.

## Cómo se juega

| Acción | Ordenador | Móvil |
|---|---|---|
| Subir el ritmo | mantener ↑ | mantener el dedo en la pantalla |
| Bajar el ritmo | soltar, o ↓ para frenar | soltar, o arrastrar hacia abajo para frenar |
| Moverse, y cruzar el muro | ← → | inclinar el dedo a un lado y dejarlo ahí |
| Saltar | dos toques cortos en ↑, o espacio | golpe hacia arriba, o tocar con otro dedo |

Lo que decide la carrera es **administrar el esfuerzo**, como al correr de verdad:

- 🟢 **Verde**, hasta 4:00 min/km: recuperas energía.
- 🟡 **Amarilla**, el umbral, hasta 3:35: casi no gastas.
- 🔴 **Roja**, hasta 3:15: la energía se vacía en unos segundos. A cero, revientas y toca ir despacio.

Solo gastas mientras aprietas. Corres contra tres rivales, y hay algún secreto que no se explica.

## Cómo se hizo

La idea, las reglas y las decisiones son de Ion ([CafeAndCode](https://cafeandcode.com)). El código lo escribió Claude, una IA, cambiando el juego sobre la marcha según lo que Ion veía al jugar.

- **Un solo archivo**, sin motor ni librerías: el paisaje se dibuja en perspectiva en un `canvas`.
- **Los corredores** son un modelo 3D animado, convertido en dibujos planos con Blender.
- **La música** es una melodía original de trikitixa que el juego toca nota a nota. Se acelera cuando corres más, y al ganar suena un irrintzi.
- **El ranking común** es un plugin de WordPress hecho para el juego.

### Un robot para medir la dificultad

Un robot que juega solo hizo miles de carreras para ajustar el juego. Imita a distintos tipos de jugador:

| Jugador simulado | Llega al túnel | Ritmo normal |
|---|---|---|
| Principiante | 40 % | 4:56 min/km |
| Popular | 52 % | 4:11 min/km |
| Bueno | 53 % | 3:35 min/km |

La mejor marca del robot es de **3:11 min/km**, en 200 carreras casi perfectas (medida antes de los últimos ajustes de daño, que no cambian los ritmos). Mide tiempos, no si el juego es divertido: eso solo lo dicen las personas.

### Lo que salió mal

- **El ordenador se bloqueó tres veces.** El registro de uno de los bloqueos señalaba a la tarjeta gráfica integrada. Ahora el juego dibuja con el procesador.
- **Un recorte equivocado borró unas 300 líneas.** Se recuperaron de una copia. Desde entonces hay copia antes de cada cambio.
- **«Mantener el ritmo» no se entendía.** Se probó con iconos, barras y avisos. Se arregló al quitarlo y poner las zonas de esfuerzo.
- **Los botones del móvil tapaban la carretera.** Se quitaron y ahora se juega con el dedo. El primer intento obligaba a arrastrar todo el rato y costaba moverse; el segundo funciona como un joystick invisible.
- **El pez no aparecía nunca** si ibas por la carretera. El robot lo confirmó: 0 de 60 carreras. Después del arreglo, 60 de 60.
- **El reloj ocupaba media pantalla.** Ahora es pequeño y redondo.
- **El primer récord salió a la primera:** 3:17. Era demasiado fácil, y hubo que rehacer los ritmos.

### El ranking y las trampas

El juego funciona en el móvil de cada jugador, así que nadie puede garantizar al 100 % que un tiempo sea real. Lo que sí hace la web es comprobar que cada carrera sea posible antes de guardarla, y rechazar lo que no cuadra. Se guarda el nombre que escribas, el tiempo, los kudos, los golpes y la fecha.

## Autoría

© 2026 Ion, CafeAndCode. Todos los derechos reservados: puedes jugar y compartir el enlace, pero no copiar ni reutilizar el juego, los dibujos o la música.
