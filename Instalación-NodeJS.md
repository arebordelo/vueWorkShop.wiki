DESCARGAR E INSTALAR NODE.JS
Lo primero que vamos hacer es descargar [Node.js](https://nodejs.org/es/) desde su página oficial. Se recomienda instalar la version LTS (la actual es la 12.13.1) 
Una vez descargado el archivo procedemos con la instalación, que no es más que seguir el wizard y dar Next.
Mencionar que conjuntamente con Node.js se va instalar el gestor de paquetes NPM.
Primero vamos a verificar que Node.js se ha instalado correctamente para esto abrimos una consola cmd y ejecutamos el siguiente comando:
```
node -v
```
Este comando retornará la versión actual de Node.js. 
Lo siguiente que vamos hacer es verificar la versión del gestor de paquetes NPM instalada, para esto usando la consola abierta ejecutamos el comando:.
```
npm -v
```

EJECUTAR UN ARCHIVO JAVASCRIPT EN EL SERVIDOR NODE
Finalmente vamos a crear un archivo JavaScript para ejecutarlo y probar la instalación de Node.js.
Para esto creamos un archivo llamado prueba.js y al que vamos agregar el siguiente código.

```
console.log('Node esta instalado correctamente!');
```

Luego nos posicionamos dentro de la ubicación donde creamos el archivo prueba.js y ejecutamos el siguiente comando desde la consola:

```
node prueba.js
```

Si todo ha ido bien nos mostrará el mensaje “Node está instalado correctamente!”.



[fuente](https://www.ecodeup.com/como-instalar-node-js-y-su-gestor-de-paquetes-npm-en-windows/)