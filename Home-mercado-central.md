Welcome to the mercado-central wiki!# Diario de Vuelo: Proyecto Mercado Central

## Estado Actual
*   **Última funcionalidad completada:** Sistema de usuarios 100% funcional (Registro, Login, Dashboard, CRUD completo de anuncios con galería de imágenes y diseño premium). El despliegue en Vercel/Netlify está estable.
*   **Tarea en curso:** **Implementación del sidebar de filtros avanzados en `resultados.html`.** Ya hemos añadido el HTML y el CSS del sidebar. El siguiente paso es conectar la lógica en `results-logic.js`.
*   **Próxima tarea planeada:** Sistema de mensajería interna.

## Stack Tecnológico
*   **Frontend:** HTML5, CSS3, JavaScript (ES6+)
*   **Backend:** Supabase (PostgreSQL, Auth, Storage)
*   **Despliegue:** Vercel / Netlify (el que esté activo)
*   **Control de Versiones:** Git

## Enlaces Clave
*   **Repositorio:** `https://github.com/carlospana19-cmyk/mercado-central`
*   **Sitio en Vivo:** `https://mercadocentral.netlify.app/` (o tu URL de Vercel)
*   **Panel de Supabase:** `https://app.supabase.com/project/tinjpodtyydloleepbmb`

## Notas de Arquitectura
*   Se utiliza un archivo `supabase-client.js` para la conexión centralizada.
*   La lógica de los formularios (`publicar` y `editar`) está unificada en `form-logic.js`.
*   El navbar es dinámico y se controla con `navbar-logic.js`.
*   La base de datos tiene una tabla `anuncios` y una tabla `imagenes` relacionadas.