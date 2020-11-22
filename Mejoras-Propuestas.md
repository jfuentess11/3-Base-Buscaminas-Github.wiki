# Implementaciones

## IMPLEMANTACIÓN 1

He añadido una cara feliz en el botón de Empezar Partida que cambiará a una cara triste si explotas una mina.

![Cara Feliz](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelEmpezar1.PNG?raw=true)
![Cara Triste](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/PanelEmpezar2.PNG?raw=true)

****

## IMPLEMENTACIÓN 2

He añadido un Diálogo Propio que permitirá cambiar el tamaño del tablero y número de minas que hay en la partida.

![Diálogo de Configuración](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/DialogoConfiguracion.png)

****

## IMPLEMENTACIÓN 3

He mejorado el sistema de abrir las casillas del tablero, de tal modo que si abres una que no tiene minas alrededor también te abrirá las adyacentes a ella y si en esta pasa lo mismo se repetiría el proceso.

También he quitado que aparezca un 0 cuando no hay minas alrededor para que se parezca más al buscaminas original y que los botones no tengan ningún texto escrito siguiendo la misma lógica anterior.

****

## IMPLEMENTACIÓN 4

He añadido la posibilidad de colocar banderas en los botones haciendo clic derecho en uno, para de esta manera señalar que ahí hay una posible mina, de esta forma no se podrá pulsar accidentalmente en esa casilla y también servirá como guía de cuantas minas creemos que hemos descubierto .

Si se pulsa por error el clic derecho o si nos damos cuenta de que nos hemos equivocado y en esa casilla no hay mina se puede quitar la bandera haciendo nuevamente clic derecho en ella.

****

## IMPLEMENTACIÓN 5

Al finalizar la partida he añadido que se muestre la ubicación de las minas por el mapa.

### SUBIMPLEMENTACIONES DE ESTA IMPLEMENTACIÓN:

* Al hacer clic en una mina, la mina en la que se clicó se pondrá con un fondo rojo haciendo entender que se ha explotado.

* Las minas que tuvieran una bandera puesta aparecerán como minas desactivadas ya que son minas que el usuario había descubierto.


**_Ejemplo Implementaciones 3, 4 y 5_**

![Implementaciones 3, 4 y 5](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/InterfazBomba.PNG)
