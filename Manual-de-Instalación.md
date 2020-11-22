# ¿Cómo puedes jugar al buscaminas?

## Creación del fichero .jar
### Pasos a seguir

_**EXPLICACIÓN PARA VISUAL STUDIO CODE**_

**1.** Debemos crear una carpeta llamada **buscaminas** dentro de `/src` que será nuestro paquete, en él meteremos todos nuestros ficheros .java

**2.** Añadiremos en la primera línea de todos los ficheros .java la línea `package buscaminas;`

**3.** Crearemos el fichero [Manifest.txt](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/Manifest.txt)

_Líneas del fichero Manifest:_

![Manifest.txt](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/Manifest.PNG)

_Debe quedar así la organización del las carpetas:_

![Organización](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/carpeta.PNG?raw=true)

**4.** La exportación del .jar podemos inicializarla de dos maneras:

> _1._ Daremos F1 para que nos salga la búsqueda de VS Code y escribiremos `jar`, nos tendrá que salir una opción llamada `Java: Export jar...`

> ![Exportar Jar1](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/exportarJar.png)

> _2._ Nos iremos a `JAVA PROJECTS` y haremos clic en `Export jar...`

> ![Exportar Jar2](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/exportarJar2.png?raw=true)

**5.** Hayas elegido la opción que sea ahora tendrás que seleccionar el _main_ del proyecto, en nuestro caso la clase `Principal`

![Elegir Main](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/ElegirClase.PNG)

Si todo ha sido correcto se nos habrá generado un fichero .jar con el nombre de la carpeta en la carpeta del proyecto.

Ahora recomiendo cambiar el nombre del fichero a **Buscaminas.jar**

[Buscaminas.jar](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/Buscaminas.jar)

***

## Iniciar el fichero .jar

### Por Línea de Comandos (cmd)

**1.** Abrir el CMD pulsando en las teclas `Win` + `R` y escribimos `cmd`

**2.** Movernos a la carpeta donde está el fichero .jar mediante el comando `cd` y _la ruta a la que queremos ir_

**3.** Escribir el comando `java -jar Buscaminas.jar`

![Comandos CMD](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/wiki/cmd.PNG)

### Por Entorno Gráfico

**1.** Hacer doble clic en el fichero **Buscaminas.jar**

### _Para finalizar, disfruta del buscaminas._



