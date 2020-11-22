# ¿Cómo Jugar al Buscaminas?

## Al iniciar el programa te saldrá este mensaje:

![Panel de Configuración](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelConfiguracion.png) 

Aquí tendrás la opción de elegir si quieres jugar una partida con los valores por defecto o quieres personalizarlos.

***

## Dialogo de Configuración

![Dialogo de Configuración](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/DialogoConfiguracion.png)

Si tu opción fue `No` se te abrirá este dialogo de configuración, en él podrás poner los valores que tu desees.

Si pones una cantidad de minas mayor al que se pueden colocar en el tablero te saltará el siguiente mensaje y deberás volver a introducir los datos

![Error Minas](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/ErrorTama%C3%B1o.PNG?raw=true)

Si no has cambiado los valores por defecto se te avisará de ello y empezarás una partida normal

![Información juego por defecto](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelInformacion.PNG)

** _Preferiblemente no escojas valores altos para un mejor funcionamiento del programa..._

***

## Interfaz de Juego

![Interfaz de juego](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/InterfazJuego.png)

Esta interfaz de juego está iniciada con los valores por defecto, lo que significa que es un `tablero de 10 * 10` y tiene `20 minas` repartidas por él.

***

### Arriba a la izquierda podemos ver el panel de `Minas`.

![Panel Minas](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelMinas.png)

En el podremos ver un recuento de cuántas minas crees que siguen activas.

Este panel se irá actualizando según vayas colocando banderas ![Bandera](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/Bandera.PNG) en las casillas que crees que hay una mina.

Si el panel está con un valor negativo significa que has colocado más banderas que minas tiene la partida, por lo tanto tendrás que revisar bien las minas que crees que has descubierto.

***

### En el centro podemos observar el botón de `Empezar` partida.

![Botón Empezar](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelEmpezar1.PNG)

Por defecto la partida ya está iniciada por lo tanto no hace falta pulsarlo.

Si se quiere reiniciar la partida en cualquier momento simplemente pulsa en él y se te volverá a generar una partida completamente nueva.

Al pulsar en él se abrirá nuevamente el mensaje del inicio del programa por si quieres cambiar la configuración.

** _Si estabas jugando con una configuración personalizada y quieres seguir en ella deberás dar clic en `No` y en el diálogo de configuración pulsar directamente en `Aceptar` ya que se habrá guardado la configuración de la partida anterior_

***

### Arriba a la derecha se encuentra el panel de `Puntuación`.

![Panel Puntación](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelPuntuaci%C3%B3n.png)

En él veremos la puntuación que vamos consiguiendo a lo largo de la partida.

Una casilla sin mina abierta es un punto.

***

### En la parte inferior se ubican las casillas del `juego`.

Deberás ir abriendo las casillas pulsando en ellas.

Si en la casilla que pulsas no hay minas alrededor se te abrirán más casillas, todas las que se abran con un solo clic también se sumarán a la puntuación.

Si tiene una mina cerca aparecerá un número en ella, indicando el número de minas que hay a su alrededor.

Si crees que en una casilla hay una mina puedes ponerle una bandera para así no abrirla por error y también para ir viendo tú cuántas minas te quedan por descubrir.

Si pulsas en una casilla que contiene una mina el juego habrá terminado.

La mina en la que pulsaste se pondrá en rojo ![Mina Explotada](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/MinaPulsada.PNG?raw=true) porque ha explotado y aparecerán el resto de minas ![Mina](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/mina.PNG) que hay por el mapa, en el caso de que hayas acertado minas con las banderas, estas aparecerán como desactivadas ![Mina Desactivada](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/MinaDesactivada.PNG) lo que te indicará cuán cerca has estado de la ansiada victoria.

**_Este podría ser un ejemplo de cómo acaba el tablero en una partida perdida:_**

![Interfaz Fin de Juego ](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/InterfazBomba.PNG)

***

### Mensaje Partida Ganada.

![Partida Ganada](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/MensajeGanar.PNG)

Si consigues abrir todas las casillas que no tienen mina habrás ganado la partida. ¡ENHORABUENA! 🏆

Para seguir jugando solo pulsa en `Aceptar` y luego en el botón de `empezar` partida.

***

### Mensaje Partida Perdida.

![Partida Perdida](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/MensajePerder.PNG)

Si tienes la mala fortuna de abrir una casilla que contiene una mina habrás perdido la partida 😢

Para seguir jugando solo pulsa en `Aceptar` y luego en el botón de `empezar` partida.

****

### Espero que lo hayas entendido todo perfectamente y disfrutes del juego.