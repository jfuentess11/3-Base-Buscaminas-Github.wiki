# ¿Cómo puedes jugar al buscaminas?

## Creación del fichero .jar

_**EXPLICACIÓN PARA VISUAL STUDIO CODE**_
1. Debemos crear una carpeta llamada **buscaminas** dentro de `/src` que será nuestro paquete, en él meteremos todos nuestros ficheros .java
2. Añadiremos en la primera línea de todos los ficheros .java la línea `package buscaminas;`
3. Crearemos el fichero [Manifest.txt](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/Manifest.txt)

Debe quedar así la organización del las carpetas:

![Organización](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/img/wiki/carpeta.PNG)

4. Ahora daremos F1 para que nos salga la búsqueda de VS Code y escribiremos `jar`, nos tendrá que salir una opción llamada `java: Export jar...`

![Exportar Jar](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/img/wiki/exportarJar.png)

Si todo ha sido correcto se nos habrá generado un fichero .jar en la carpeta del proyecto.

[Buscaminas.jar](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/Buscaminas.jar)

Ahora recomiendo cambiar el nombre del fichero a **Buscaminas.jar**

## Iniciar el fichero .jar

**_Por Línea de Comandos (cmd)_**

1. Abrir el CMD y movernos a la carpeta donde esta el fichero .jar mediante el comando `cd` y la ruta a la que queremos ir
2. Escribir el comando `java -jar Buscaminas.jar`

![Comandos CMD](https://github.com/jfuentess11/3-Base-Buscaminas-Github/blob/master/img/wiki/cmd.PNG)

_**Por Entorno Gráfico**_
1. Hacer doble clic en el fichero **Buscaminas.jar**






