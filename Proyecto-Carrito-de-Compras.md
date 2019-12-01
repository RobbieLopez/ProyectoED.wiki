# Proyecto "Carrito de Compras"

El proyecto desarrollado carrito de compras consiste en un programa que permita al usuario ingresar a una lista de productos y pueda agregarlos a una lista personal. Al finalizar con su lista se le indicara que compro y cual es la cantidad que deberá pagar.
## Objetivos:

Desarrollar una aplicación en lenguaje C que simule la lista de compras de un supermercado o tienda en linea a nivel de consola.
 
## Objetivos específicos:
Desarrollar las funciones que permitan agregar, mostrar y eliminar los productos de un ticket de compras y que muestre el precio total a pagar al final.

## Introducción:
El proyecto "Carrito de compras" fue desarrollado con la intención de emular la compra de productos en establecimientos como centros comerciales, tiendas de conveniencia, entre otros; para lo cual fue de vital importancia conocer la lógica y forma en la que trabajan las diferentes estructuras de datos. 

El software despliega un menú donde le muestra al usuario una lista de productos con el código del producto así como opciones a realizar para agregar a su carrito de compras. Las acciones que puede realizar el usuario son las siguientes:

### 1. Agregar Producto

El usuario puede agregar un producto a su carrito de compras, para lo cual se le pide que ingrese el código del producto así como la cantidad.

### 2. Mostrar productos.

Esta opción le permite al usuario visualizar la cantidad de diferentes productos que tiene agregados a la lista, le muestra al usuario la información de el código del producto que compro, la cantidad y el precio de cada uno.

### 3. Eliminar

El usuario puede eliminar en cualquier momento productos que haya ingresado a la lista, se le pide ingresar el número que tiene asignado en la lista de compras, esto quiere decir que buscara el producto en el orden en el que fue agregado a su carrito de compras.  

### 4.- Total 

Si el usuario selecciona esta opción el sistema desplegará un mensaje donde se le indica la cuantos productos diferentes compro, la cantidad de productos totales y el precio final a pagar.

## Justificación
Para el desarrollo del software se descartaron usar las siguientes estructuras:

* Colas: Como sabemos las colas tienen la principal característica que el primer dato que entra es el primero que sale. Esto podría funcionar para un check List pero no para nuestro proyecto.
* Pilas: El comportamiento de esta estructura no nos es útil para resolver la problemática, no vimos viable usarla porque no tiene ningún uso real en nuestro carrito de compras. 
* Árbol AVL: Usar un árbol auto balanceado como lo es un  Árbol AVL no tenia ningún uso real en nuestro proyecto.
* Árbol B: Nuestro equipo comprendió que sirve para almacenar cantidades de datos muy grandes, pero no logramos programarlo, aunque conocemos sus principales funciones que son inserción, búsqueda, eliminación y balanceo. Aún así es una estructura empleada cuando el número de datos para almacenar son muy grandes.

Las estructuras que si se tomaron en consideración pero no fueron usadas son:
* Tabla Hash: Se pensó en un principio para permitirle al usuario un inicio de sesión pero no se logró realizar una función hash adecuada, para el proyecto solo era como un extra, no era vital para el funcionamiento del software por lo que fue descartado.
* Pila de Listas: Fue pensado para que un administrador agregará productos, pero no se logró conectar con la función principal que era un carrito de compras,  consideramos que respecto a la problemática era un modulo extra por lo que fue descartado.
* Árbol Binario de Búsqueda: Esta estructura fue la más considerada ya que si permitía al usuario, pero fue descartado ya si el usuario ingresa los datos en orden decreciente o creciente se formaría una lista.

Finalmente la estructura que fue propuesta y seleccionada para resolver la problemática del programa fue "Lista de Listas"

La lista se listas como su nombre indica es una lista que se compone de listas. Consideramos que está estructura era la más conveniente ya que necesitábamos ingresar a los datos de un producto de forma ordenada y que estos datos fueran colocados de forma ordenada en otra lista, logrando que se pareciera a un carrito se compras. También gracias a está estructura se nos facilito poder realizar la función "Total". 


