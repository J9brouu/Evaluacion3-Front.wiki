# Documentación del Proyecto: Antigüedades Sthandier

## Descripción General

Este proyecto es una página web desarrollada con **React** y **Material UI** para la tienda Antigüedades Sthandier. El sitio es completamente responsivo y está orientado a mostrar productos, información de la tienda, preguntas frecuentes y un formulario de contacto para reservas. Incluye banners, galerías, enlaces útiles y navegación amigable.

---

## Estructura del Proyecto

```
src/
│
├── assets/                  # Imágenes y recursos gráficos
│
├── components/              # Componentes reutilizables de la UI
│   ├── Header.jsx
│   ├── Footer.jsx
│   ├── Banner.jsx
│   ├── ProductCard.jsx
│   ├── Gallery.jsx
│   └── ...otros componentes
│
├── pages/                   # Vistas principales
│   ├── Home.jsx
│   ├── Productos.jsx
│   ├── AboutUs.jsx
│   ├── Faqs.jsx
│   └── Reserva.jsx
│
├── App.jsx                  # Componente principal de la aplicación y rutas
├── App.css                  # Estilos globales
├── index.css                # Estilos base
└── main.jsx                 # Punto de entrada de React
```

---

## Componentes Principales

1. **Header**
   - Barra de navegación superior con logo y enlaces a las secciones principales.
   - Menú hamburguesa responsivo para móviles.
2. **Banner**
   - Imagen de portada con título y subtítulo.
   - Botón de acción para navegar a productos o reservas.
3. **ProductCard**
   - Muestra información de cada producto: imagen, nombre, descripción y precio.
   - Botón para reservar o ver detalles.
4. **Gallery**
   - Galería de imágenes de la tienda o productos destacados.
   - Adaptada a dispositivos móviles y escritorio.
5. **Footer**
   - Información de contacto: dirección, correo, teléfono.
   - Enlaces a redes sociales y mapa embebido.
6. **Formulario de Reserva**
   - Permite a los usuarios enviar una solicitud de reserva.
   - Validación de campos y notificación de éxito con SweetAlert2.
7. **FAQs**
   - Lista de preguntas frecuentes obtenidas desde una API o archivo local.
   - Diseño claro y accesible.

---

## Responsividad

- Todos los componentes utilizan breakpoints (`xs`, `sm`, `md`) de Material UI.
- Imágenes y contenedores usan `width: 100%` y `maxWidth` para adaptarse a cualquier dispositivo.
- Menús y galerías cambian su disposición según el tamaño de pantalla.
- El formulario y las listas se adaptan a móviles.

---

## Dependencias Principales

- **React**: Librería principal para la UI.
- **Vite**: Herramienta de desarrollo y build.
- **Material UI**: Componentes y estilos responsivos.
- **@mui/icons-material**: Íconos para la interfaz.
- **React Router DOM**: Navegación entre páginas.
- **SweetAlert2**: Notificaciones y alertas.
- **Swiper**: Carrusel de imágenes.

---

## Cómo ejecutar el proyecto

1. Instala las dependencias:
   ```sh
   npm install
   ```

2. Inicia el servidor de desarrollo:
   ```sh
   npm run dev
   ```

3. Abre [http://localhost:5173](http://localhost:5173) en tu navegador.

---

## Personalización

- Puedes cambiar imágenes en la carpeta `src/assets/`.
- Los textos y enlaces se pueden editar en los componentes correspondientes.
- Los estilos globales están en `App.css` e `index.css`.

---

## Buenas Prácticas

- Mantén los componentes reutilizables en la carpeta `components`.
- Usa la carpeta `pages` para las vistas principales.
- Utiliza ESLint para mantener la calidad del código.
- Sigue la convención de nombres y estructura de carpetas para facilitar el mantenimiento.

---

## Autoría

- Desarrollado por:  
- Jonathan Ortiz C.
- Camila Meyer Z.
- Año: 2025