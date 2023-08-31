Autenticación (auth):  "Mesero/a debe poder ingresar al sistema, si el admin ya le ha asignado credenciales". Esta historia implica que los meseros deben poder iniciar sesión en el sistema utilizando sus credenciales
**Tarea: ** 
Implementar el endpoint POST /login para crear un token de autenticación.

Órdenes (orders):  

"Mesero/a debe poder tomar pedido de cliente/a". Esta historia involucra la capacidad de los meseros para tomar y gestionar pedidos de los clientes.
**Tareas:** 
Manipulación de órdenes:
* Mostrar Lista de Productos: Mostrar una lista de productos disponibles en el menú, junto con sus nombres, descripciones y precios, para que los meseros puedan seleccionarlos al tomar el pedido.

** Método de Backend: 
GET/products

* Agregar Productos al Pedido: Permitir a los meseros agregar productos al pedido de manera interactiva. Esto podría implicar la selección de productos desde la lista, especificación de cantidades y opciones adicionales si es necesario.

** Método de Backend: 
POST/product

Eliminar Productos del Pedido:
Brindar la opción de eliminar productos del pedido en caso de que se cometan errores o cambios.

** Método de Backend: 
DELETE/product

Calcular Total del Pedido:
Automáticamente calcular el total del pedido en función de los productos seleccionados y sus cantidades, mostrando este valor en tiempo real.

Guardar Pedido en Base de Datos:
Al finalizar de tomar el pedido, guardar la información del pedido en la base de datos, asociándola con el cliente y la mesa correspondiente.

** Método de Backend: POST/orders

Generar Número de Pedido:
Productos (products):  "Administrador(a) de tienda debe administrar a sus productos". Esta historia implica que el administrador debe tener la capacidad de gestionar los productos disponibles en el menú.
**Tareas:**
Manipulación de productos:
listar, crear, obtener, modificar y eliminar productos.

** Método de Backend: GET/orders/{orderId}

Usuarios (users): "Administrador(a) de tienda debe administrar a sus trabajadorxs". Esta historia se refiere a la gestión de las usuarias (trabajadoras) en el sistema. 
**Tareas**: 
Manipulación de usuarias:
listar, crear, obtener, modificar y eliminar usuarias.
GET, POST, GET, PATCH y DELETE