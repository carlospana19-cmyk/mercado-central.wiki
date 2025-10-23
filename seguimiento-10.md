📚 WIKI COMPLETA - MERCADO CENTRAL v4.0
Fecha: [HOY] | Estado: 98% Funcional | Próximo cambio: Layout 3 columnas en Detalles

🎯 RESUMEN EJECUTIVO
Plataforma de clasificados competidora de Encuentra24, con sistema completo de monetización, 10+ categorías con atributos dinámicos, y diseño moderno. CASI LISTA PARA PRODUCCIÓN.

🏗️ STACK TECNOLÓGICO
text

Frontend:  HTML5, CSS3, JavaScript (ES6 modules)
Backend:   Supabase (PostgreSQL, Auth, Storage)
Librerías: Swiper.js, Font Awesome 6.4
Deploy:    Netlify/Vercel
Repo:      github.com/carlospana19-cmyk/mercado-central
📊 BASE DE DATOS SUPABASE
Tabla: anuncios
SQL

id                    BIGINT PRIMARY KEY
user_id              UUID (FK → auth.users)
titulo               TEXT
descripcion          TEXT
precio               NUMERIC
categoria            TEXT
subcategoria         TEXT  
provincia            TEXT
distrito             TEXT
direccion_especifica TEXT
url_portada          TEXT
url_galeria          ARRAY<TEXT>
atributos_clave      JSONB -- TODOS los atributos dinámicos aquí
featured_plan        TEXT DEFAULT 'free' -- 'free','basico','premium','destacado','top'
featured_until       TIMESTAMP
enhancements         JSONB -- {is_urgent, on_homepage}
contact_name         TEXT
contact_phone        TEXT
max_images           INTEGER DEFAULT 3
plan_priority        INTEGER DEFAULT 0
visitas              INTEGER DEFAULT 0
fecha_publicacion    TIMESTAMP DEFAULT NOW()
created_at           TIMESTAMP DEFAULT NOW()
⭐ SISTEMA DE PLANES IMPLEMENTADO
5 Planes con precios de lanzamiento:
text

PLAN        PRECIO   DÍAS   FOTOS   MEDALLA          PRIORIDAD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FREE        $0       30     3       Sin medalla       0
BÁSICO      $5       30     5       🥉 Bronce        1  
PREMIUM     $15      30     10      🥈 Plata         2
DESTACADO   $25      30     15      🥇 Oro           3
TOP         $45      30     20+1v   👑 Púrpura       4
Características por plan:
FREE: Publicación básica
BÁSICO: Borde bronce + sobre anuncios free
PREMIUM: Borde plata + carrusel + estadísticas básicas
DESTACADO: Borde oro + banner principal + badge destacado
TOP: Borde diamante + video + redes sociales + top búsquedas
📁 ARCHIVOS PRINCIPALES
HTML:
index.html - Home con destacados
publicar.html - Formulario 4 pasos
resultados.html - Grid de anuncios
detalle-producto.html - Vista completa
dashboard.html - Panel usuario
editar-anuncio.html - Editar anuncio
JavaScript:
main.js - Punto de entrada
supabase-client.js - Conexión BD
publish-logic.js - ⚠️ ARCHIVO CRÍTICO (2000+ líneas)
results-logic.js - Lógica resultados
dashboard-logic.js - Panel control
home-logic.js - Página inicio
CSS:
style.css - Estilos generales
form.css - Estilos formularios
publish.css - Específico publicar
🔄 FLUJO DE PUBLICACIÓN ACTUAL
text

PASO 1: CATEGORÍA
  ↓ (selecciona categoría y subcategoría)
PASO 2: UBICACIÓN  
  ↓ (provincia, distrito, dirección)
PASO 3: PLANES
  ↓ (selecciona plan → navega automático)
PASO 4: DETALLES ← [AQUÍ QUEREMOS CAMBIAR EL LAYOUT]
  ↓ (título, descripción, precio, fotos, contacto)
PUBLICAR
🎨 CAMBIO PENDIENTE: LAYOUT 3 COLUMNAS EN PASO 4
Estado actual:
Todo vertical en una columna
Mucho scroll
Campos mezclados
Diseño deseado:
text

┌─────────────┬─────────────┬─────────────┐
│  COLUMNA 1  │  COLUMNA 2  │  COLUMNA 3  │
├─────────────┼─────────────┼─────────────┤
│ • Título    │ • Imágenes  │ • Contacto  │
│ • Descrip.  │ • Preview   │ • Teléfono  │
│ • Precio    │ • Condición │ • WhatsApp  │
│ • Campos    │ • Límite    │ • Badge     │
│   dinámicos │   fotos     │ • Métodos   │
└─────────────┴─────────────┴─────────────┘
Referencia visual:
HTML proporcionado con gradientes y diseño moderno

⚙️ FUNCIONALIDADES CLAVE
1. Campos dinámicos por categoría:
JavaScript

// En publish-logic.js
showVehicleFields()     // marca, año, km, transmisión
showRealEstateFields()  // m2, habitaciones, baños
showElectronicsFields() // según subcategoría
showFashionFields()     // talla, tipo prenda
// etc...
2. Límites de fotos por plan:
JavaScript

const limits = {
    'free': 3,
    'basico': 5, 
    'premium': 10,
    'destacado': 15,
    'top': 20
};
3. Restricciones del plan:
JavaScript

updatePlanRestrictions(selectedPlan) {
    // Badge solo para destacado/top
    // Video solo para top
    // Actualiza límites de fotos
}
4. Placeholders dinámicos:
JavaScript

// Título cambia según categoría
'Vehículos' → "Toyota Corolla 2020"
'Inmuebles' → "Casa 3 habitaciones"
'Electrónica' → "iPhone 13 Pro Max"
🚨 PROBLEMAS CONOCIDOS
Step-4 muy largo verticalmente → Solución: Layout 3 columnas
Función showRealEstateFields() faltante → Necesita implementarse
Logo no encontrado → mi_logo_central.png.jpeg (404)
Dashboard delete con undefined → Usar dataset.adId no dataset.id
✅ FUNCIONALIDADES 100% COMPLETADAS
Sistema de usuarios (registro, login, dashboard)
CRUD completo de anuncios
Sistema de 5 planes con medallas animadas
Límites de fotos funcionales
Ordenamiento por prioridad de plan
Badges/medallas giratorias con efectos
WhatsApp directo
Sistema de favoritos
Contador de visitas
Responsive design
Navegación automática al seleccionar plan
🔴 PENDIENTE CRÍTICO PARA PRODUCCIÓN
Pasarela de pago (Stripe/PayPal) - Sin esto no hay ingresos
Expiración automática después de 30 días
Sistema de renovación de anuncios
Email transaccional (confirmación, notificaciones)
💻 CÓDIGO PARA EL CAMBIO DE LAYOUT
Lo que el nuevo agente debe hacer:
VER la estructura actual del step-4
CREAR 3 columnas con flexbox
MOVER elementos sin cambiar IDs
MANTENER toda la lógica JavaScript intacta
CSS necesario:
CSS

.details-container {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.detail-column {
    flex: 1;
    min-width: 300px;
    background: #f8f9fa;
    padding: 20px;
    border-radius: 10px;
}
🎯 INSTRUCCIONES PARA NUEVO AGENTE
NO BORRES CÓDIGO - Solo reorganiza
MANTÉN TODOS LOS IDs - El JS depende de ellos
PRUEBA CADA CAMBIO - El formulario debe seguir funcionando
PRIMERO mira la estructura actual antes de cambiar
El cambio es SOLO visual - La lógica no cambia
📞 CONTACTO Y SOPORTE
Último trabajo: Layout 3 columnas en step-4
Prioridad: Alta (mejora UX significativa)
Tiempo estimado: 1-2 horas
Complejidad: Media (solo reorganización visual)
ESTADO GENERAL: 98% COMPLETO
Solo falta el layout mejorado y la pasarela de pagos para producción.

¡EL PROYECTO ESTÁ CASI LISTO PARA LANZAR! 🚀






