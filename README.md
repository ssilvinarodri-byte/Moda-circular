# Moda Circular — segunda mano premium

Incluye Mujer, Hombre, Niños, Accesorios, subcategorías, buscador, filtros, carrito, suma automática, WhatsApp, panel para cargar foto/precio/talle/estado y backend preparado para Mercado Pago Checkout Pro.

## Cargar fotos
El botón + permite agregar prendas desde la web. En esta demo se guardan SOLO en el navegador usando localStorage. Para un panel real que guarde fotos para todos los clientes hace falta conectar base de datos y almacenamiento (por ejemplo Supabase/Firebase o backend propio).

## Mercado Pago
El Access Token es secreto. No debe ponerse en HTML/JS público. Configurá en el servidor:
MP_ACCESS_TOKEN=TU_TOKEN_PRIVADO
PUBLIC_URL=https://tu-dominio.com

Instalar:
npm install
npm start

GitHub Pages sirve para mostrar la parte visual, pero no ejecuta server.js. Para pagos reales necesitás hosting Node.js.
