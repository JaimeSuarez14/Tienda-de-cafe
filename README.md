# Café Delicioso - Tienda en Línea de Café

## Descripción del Proyecto

**Café Delicioso** es una aplicación web de una tienda de café que permite a los clientes navegar por una variedad de productos de café, agregar items al carrito de compras y completar pedidos. El sitio está diseñado con una interfaz atractiva y responsiva, ofreciendo una experiencia de usuario fluida para la selección y compra de diferentes tipos de bebidas de café.

El proyecto incluye las siguientes funcionalidades principales:

- **Catálogo de productos**: Muestra una variedad de cafés incluyendo Frappés, Expressos (Americanos), y otras especialidades
- **Carrito de compras**: Permite agregar, ver y gestionar productos seleccionados con cálculo de totales
- **Sistema de autenticación**: Login y registro de usuarios con almacenamiento en localStorage
- **Responsive Design**: La interfaz se adapta correctamente a dispositivos móviles y de escritorio
- **Animaciones y efectos**: Utiliza CSS modernas y animaciones para mejorar la experiencia de usuario

## Tecnologías Utilizadas

El proyecto está construido con tecnologías web fundamentales, sin dependencias de frameworks pesados:

- **HTML5**: Estructura semántica de las páginas web
- **CSS3**: Estilización avanzada con múltiples archivos CSS organizados por funcionalidad:
  - `style-main.css`: Estilos principales de la página
  - `style-cabecera.css`: Estilos de la cabecera/navegación
  - `style-login.css`: Estilos del formulario de login
  - `style-register.css`: Estilos del formulario de registro
  - `style-pedido.css`: Estilos del proceso de pedido
  - `style-register.css`: Estilos del registro
  - `style-ubicacion.css`: Estilos de la sección de ubicación
  - `style-contacto.css`: Estilos de la sección de contacto
  - `style-detalle.css`: Estilos de las páginas de detalle de productos
  - `carrito.css`: Estilos específicos del carrito de compras
  - `agregar.css`: Estilos de la página agregar.html

- **JavaScript Vanilla**: Interactividad y lógica del lado del cliente:
  - `codigo/menu.js`: Manejo del menú móvil
  - `codigo/logueado.js`: Control de estado de sesión de usuario
  - `codigo/listaCarrito.js`: Visualización del carrito de compras
  - `codigo/login.js`: Funcionalidad del formulario de login
  - `codigo/register.js`: Funcionalidad del registro de clientes
  - `codigo/agregar.js`, `carrito.js`, `detalle.js`: Lógica de carrito y detalles

- **Ion Icons**: Biblioteca de iconos utilizada a través de CDN (`https://unpkg.com/ionicons@7.1.0/dist/ionicons/`)
- **Font Awesome**: Iconos adicionales para la interfaz (`https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css`)
- **LocalStorage**: Almacenamiento persistente para el carrito de compras y datos de usuario

## Estructura del Proyecto

```
/img/              - Imágenes del logo y productos de café
/css/              - Archivos de estilos CSS organizados
/codigo/           - Scripts JavaScript organizados por funcionalidad
/*.html            - Páginas web (main, login, register, carrito, detalle, contacto, etc.)
README.md          - Documentación del proyecto
```

Páginas principales incluidas:
- `main.html`: Página principal con catálogo de productos
- `login.html`: Formulario de inicio de sesión
- `register.html`: Formulario de registro de nuevos clientes
- `carrito.html`: Visualización y gestión del carrito de compras
- `pedido.html`: Página de proceso de pedido
- `pagoAgentes.html`, `pagoTarjeta.html`, `pagoYape.html`: Opciones de pago
- `contacto.html`: Información de contacto
- `nosotros.html`: Información sobre la empresa
- `ubicacion.html`: Ubicación de la tienda
- Varias páginas de detalle de productos (frappes, Americanos, etc.)

## Sugerencias para Mejoras Futuras

Para evolucionar el proyecto y añadir nuevas funcionalidades, se proponen las siguientes mejoras:

### 1. Integración de Base de Datos
- Reemplazar el uso de `localStorage` por una base de datos real (SQLite, PostgreSQL, o Firebase Firestore)
- Esto permitiría persistencia de datos entre sesiones y múltiples usuarios concurrentes

### 2. Autenticación de Usuarios
- Implementar un sistema de autenticación seguro con hashing de contraseñas
- Integrar con servicios como Auth0 o Firebase Authentication
- Agregar recuperación de contraseña por email

### 3. Carrito Persistente y Checkout
- Implementar un carrito que persista incluso después de recargar la página
- Integrar con pasarelas de pago reales (Stripe, PayPal) para procesar transacciones
- Agregar generación de recibos y historiales de pedidos

### 4. Panel de Administración
- Desarrollar un panel de control para gestionar productos, ver pedidos y estadísticas
- Permitir agregar/eliminar productos del catálogo desde la interfaz
- Estadísticas de ventas y productos más populares

### 5. Mejoras de UI/UX
- Agregar filtros y búsqueda de productos por nombre, categoría o precio
- Implementar vistas de producto con zoom de imágenes
- Agregar reseñas y calificaciones de productos
- Mejorar la accesibilidad (contraste, tamaño de texto, navegación por teclado)

### 6. Features Adicionales
- Implementar sistema de códigos de descuento/cupones
- Agregar opción de personalización de bebidas (tamaño, tipo de leche, shotes adicionales)
- Integrar geolocalización para mostrar la tienda más cercana
- Agregar un sistema de fidelidad o puntos para clientes recurrentes

### 7. Performance y SEO
- Optimizar el tamaño de las imágenes para web
- Implementar lazy loading para imágenes y componentes
- Mejorar el SEO con meta tags descriptivos y datos estructurados
- Agregar sitemap.xml y robots.txt

### 8. Testing y Depuración
- Agregar tests unitarios para la lógica de JavaScript
- Implementar validación de formularios más robusta
- Agregar manejo de errores más detallado en las APIs

### 9. Internacionalización
- Agregar soporte para múltiples idiomas
- Formateo de precios según la región
- Adaptación de cantidades y medidas

### 10. Despliegue y Hosting
- Migrar a un servicio de hosting profesional (Netlify, Vercel, GitHub Pages)
- Configurar dominios personalizados
- Implementar HTTPS y certificados SSL
- Configurar CI/CD para despliegues automáticos

---

*Proyecto creado como una tienda en línea de café con tecnologías web modernas. Ideal para expansión futura con funcionalidades de e-commerce completas.*