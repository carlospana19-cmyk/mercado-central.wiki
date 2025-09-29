

Diario de Vuelo: Proyecto Mercado Central
Este documento resume el estado, la arquitectura y el historial de desarrollo del proyecto "Mercado Central" para garantizar una continuación fluida de las operaciones.

1. Resumen del Proyecto
Misión: Desarrollar una plataforma web de anuncios clasificados moderna y funcional. Los usuarios pueden registrarse, publicar anuncios con múltiples imágenes, buscar productos y gestionar sus publicaciones.

2. Pila Tecnológica (Stack)
Frontend: HTML5, CSS3, JavaScript (ES6+)
Backend y Base de Datos (BaaS): Supabase
Autenticación: Supabase Auth (Manejo de usuarios, login, registro).
Base de Datos: Supabase Database (PostgreSQL).
Almacenamiento: Supabase Storage (Para imágenes de anuncios).
Librerías Externas:
Swiper.js: Para carruseles de imágenes interactivos en las tarjetas de producto.
Tailwind CSS: Utilizado en algunas secciones para prototipado rápido de estilos (ej. sección de precios).
3. Arquitectura del Proyecto (Estructura de Archivos Clave)
La aplicación sigue una estructura modular donde cada página HTML principal tiene su propio archivo de lógica JavaScript.

supabase-client.js: Archivo central que inicializa y exporta el cliente de Supabase para ser usado en toda la aplicación.
style.css: Hoja de estilos principal y unificada.
index.html / home-logic.js: Página de inicio con el buscador principal.
publicar.html / form-logic.js: Formulario para la creación de nuevos anuncios.
resultados.html / results-logic.js: Página que muestra los resultados de una búsqueda.
detalle-producto.html / product-detail-logic.js: Página para ver los detalles completos de un solo anuncio.
dashboard.html / dashboard-logic.js: Panel de control del usuario para ver y gestionar sus propios anuncios.
editar-anuncio.html / editar-anuncio-logic.js: Formulario precargado para editar un anuncio existente.
login.html / registro.html / auth-logic.js: Páginas y lógica para la autenticación de usuarios.
4. Esquema de la Base de Datos (Supabase)
Tabla anuncios:

id: (PK) Identificador único del anuncio.
user_id: (FK a auth.users.id) Identifica al propietario del anuncio.
titulo: TEXT.
descripcion: TEXT.
precio: FLOAT.
categoria: TEXT.
ubicacion: TEXT.
url_portada: TEXT. URL de la imagen principal del anuncio.
Tabla imagenes:

id: (PK) Identificador único de la imagen.
anuncio_id: (FK a anuncios.id) Vincula la imagen a un anuncio específico.
url_imagen: TEXT. URL pública de la imagen en el Storage.
Tabla categorias:

id: (PK) Identificador único.
nombre: TEXT. Nombre de la categoría (ej. "Vehículos").
grupo: TEXT. Grupo al que pertenece para la visualización jerárquica (ej. "Marketplace").
Supabase Storage:

Bucket imagenes_anuncios: Almacena todos los archivos de imagen. Está configurado como público para permitir la visualización directa de las URLs.
5. Hitos de Desarrollo Alcanzados
Autenticación de Usuarios: Flujo completo de registro e inicio de sesión funcional.
Sistema de Categorías Dinámico: Los selectores de categoría en los formularios y la búsqueda se pueblan desde la tabla categorias de la base de datos.
Publicación de Anuncios: El formulario en publicar.html permite a los usuarios crear un nuevo anuncio, subir una imagen de portada y una galería de imágenes. Los datos se guardan correctamente en las tablas anuncios e imagenes, y los archivos se suben a Storage.
Visualización de Resultados: La página resultados.html muestra los anuncios de forma correcta, incluyendo un carrusel de imágenes (portada + galería) funcional en cada tarjeta de producto.
Página de Detalle: detalle-producto.html muestra toda la información de un anuncio, incluyendo la galería de imágenes completa con miniaturas interactivas.
Panel de Control de Usuario: dashboard.html lista los anuncios del usuario logueado, con botones funcionales de "Editar" y "Borrar".
Carga de Datos para Edición: editar-anuncio.html carga correctamente todos los datos de un anuncio existente, incluyendo sus imágenes, preparando el formulario para la edición.
6. Estado Actual y Problema Pendiente
Última Tarea en Progreso: Implementación de la funcionalidad para eliminar imágenes al editar un