# PRÁCTICA 1. TIENDA ONLINE

En esta primera práctica creamos una página web. Implementamos tanto la parte de back-end (servidor web) como la de front-end (lo que ve el usuario).

### Implementación Servidor Web
* Implementamos el servidor web utilizando nodejs.
* Utilizamos los módulos de url, http, fs. 
* El servidor escucha en el puerto 9000. Además, sirve archivos html, js, css e imágenes.
* Si se le solicita algún recurso no disponible salta página html de error. 

### Implementación Front-end
* Implementado con páginas estáticas html y css. 
* Tenemos página principal con 5 productos. 
* Pinchando en cada artículo (o en su nombre) te deriva a otra página en la que se ve la imagen en un tamaño mayor y una descripción de los distintos productos que componen el artículo. 
* Desde dicha página con la descripción se puede volver a la página principal. 

### Funcionamiento

1. Abrimos un terminal
2. Lanzamos la siguiente instrucción: `node tienda.js`
3. Abrimos un navegador (se recomienda Navegador web Firefox)
4. Nos conectamos al servidor indicando la dirección: `localhost:9000` o `127.0.0.1:9000`

### Mejoras
He añadido música en cada una de las páginas. 
En la página principal se podrá escuchar un hilo musical mientras que se visita la misma, y cada vez que visitemos cada una de las páginas de los distintos productos, se reproducirá una música diferente. 



