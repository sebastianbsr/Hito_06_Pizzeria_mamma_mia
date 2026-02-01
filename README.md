# 🍕 Pizzería Mamma Mia! — Hito 6 (React + Vite)

Proyecto de la app **Pizzería Mamma Mia!** desarrollado con **React + Vite**.  
En este hito se incorpora **Context API** para manejar el carrito de compras de forma global.

## ✅ Requerimientos implementados

### Hito 1
- Componentes base: `Navbar`, `Home`, `Footer`, `Header`, `CardPizza`
- **Navbar**
  - Botones siempre visibles: **Home** y **Total**
  - Render condicional según `token`:
    - `token = true` → `Profile` y `Logout`
    - `token = false` → `Login` y `Register`
- **Home**
  - Renderiza `Header` y pizzas mediante `CardPizza`
- **CardPizza**
  - Muestra imagen, nombre, ingredientes y precio formateado
  - Botones “Ver más” y “Añadir” (sin funcionalidad inicial)
- **Footer**
  - Texto final del sitio

### Hito 2
- Vistas/componentes:
  - `RegisterPage`
  - `LoginPage`
- Manejo de formularios con `useState`
- Validaciones y mensajes de éxito/error

### Hito 3
- Renderización dinámica en `Home` usando `.map()`
- Vista `Cart` con:
  - Aumentar/disminuir cantidad (`+ / -`)
  - Eliminar producto si la cantidad llega a 0
  - Calcular y mostrar total del pedido
  - Botón “Pagar” (sin funcionalidad)

### Hito 4
- Consumo de API con `fetch` + `useEffect`
- `Home` obtiene pizzas desde:
  - `GET http://localhost:5000/api/pizzas`
- `Pizza` obtiene el detalle de una pizza desde:
  - `GET http://localhost:5000/api/pizzas/p001`

### Hito 5
- Navegación con **React Router**
- Rutas implementadas:
  - `/` → Home
  - `/register` → Register
  - `/login` → Login
  - `/cart` → Cart
  - `/pizza/p001` → Pizza
  - `/profile` → Profile
  - `/404` → NotFound
- Cualquier ruta no existente redirige a `/404`
- `Navbar` navega con `Link` (incluye acceso a `/cart` desde el total)

### Hito 6
- Carrito implementado con **Context API**
- `CartProvider` envuelve la aplicación (en `main.jsx`)
- Estado global del carrito consumido en:
  - `Navbar` (total global)
  - `Home` (agregar productos)
  - `Cart` (sumar/restar/eliminar y total)
- El total mostrado en `Navbar` y `Cart` se mantiene sincronizado

## 🧱 Tecnologías usadas
- React
- Vite
- Bootstrap (opcional)
- Backend local (API pizzas)
- React Router DOM
- Context API

## ▶️ Ejecución del proyecto (Frontend + Backend)

### 1) Levantar Backend (API)
En una terminal:

```bash
cd backend
npm install
npm start
