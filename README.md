# Entrega 2 - Backend con WebSockets

## Descripción

Este proyecto corresponde a la **Entrega N°2 del curso de Backend**.
Se parte de la API desarrollada en la Entrega 1 y se agregan **vistas con Handlebars y actualización en tiempo real utilizando WebSockets (Socket.io)**.

El sistema permite:

* Gestionar productos y carritos mediante una API REST
* Visualizar productos en una vista renderizada con Handlebars
* Actualizar la lista de productos en tiempo real al agregar o eliminar productos

---

# Tecnologías utilizadas

* Node.js
* Express
* Express Handlebars
* Socket.io
* File System (persistencia en archivos JSON)

---

# Instalación

1. Clonar el repositorio

```bash
git clone https://github.com/juanhernz/Entrega1_hernandez.git
```

2. Instalar dependencias

```bash
npm install
```

3. Ejecutar el servidor

```bash
node src/app.js
```

El servidor se ejecutará en:

```
http://localhost:8080
```

---

# Estructura del proyecto

```
src
 ├── app.js
 ├── managers
 │    ├── ProductManager.js
 │    └── CartManager.js
 ├── routes
 │    ├── products.router.js
 │    ├── carts.router.js
 │    └── views.router.js
 ├── views
 │    ├── layouts
 │    │    └── main.handlebars
 │    ├── home.handlebars
 │    └── realTimeProducts.handlebars
 └── public
      └── js
           └── realtime.js
```

---

# Vistas

## Home

Ruta:

```
GET /
```

Muestra la lista de productos utilizando **Handlebars**.

---

## Real Time Products

Ruta:

```
GET /realtimeproducts
```

Muestra la lista de productos y permite:

* Agregar productos
* Eliminar productos

La lista se actualiza **automáticamente mediante WebSockets**.

---

# API Endpoints

## Productos

```
GET /api/products
```

Obtiene todos los productos.

```
GET /api/products/:pid
```

Obtiene un producto por ID.

```
POST /api/products
```

Crea un producto.

```
PUT /api/products/:pid
```

Actualiza un producto.

```
DELETE /api/products/:pid
```

Elimina un producto.

---

## Carritos

```
POST /api/carts
```

Crea un carrito.

```
GET /api/carts/:cid
```

Obtiene los productos de un carrito.

```
POST /api/carts/:cid/product/:pid
```

Agrega un producto al carrito.

---

# Persistencia

La información se guarda en archivos JSON dentro de la carpeta:

```
/data
```

* `products.json`
* `carts.json`

---

# Autor

Juan Hernandez
