# Plataforma automotriz

Primera implementación ejecutable: sitio público y panel privado para publicar inventario, registrar consultas/clientes y confirmar ventas. La marca indicada por el usuario es **Daseb Autos**; el logo y los colores oficiales todavía están pendientes.

## Requisitos y ejecución

- Node.js 18 o superior. Esta entrega usa módulos incluidos en Node y no necesita `npm install`.
- Ejecutar `node server.js` y abrir [http://daseb-autos.localhost:3000](http://daseb-autos.localhost:3000).
- Panel: [http://daseb-autos.localhost:3000/admin](http://daseb-autos.localhost:3000/admin).
- Acceso inicial local: `admin@local.test` / `cambiar123`. Es solo para desarrollo. El servidor local no debe exponerse a Internet ni usarse con información real antes de sustituir la autenticación y almacenamiento locales.
- Los vehículos y registros se conservan en `data/store.json`; las fotos elegidas en el equipo quedan en `uploads/`.
- Para conectar WhatsApp Business, copia `.env.example` a `.env`, escribe el número internacional de Daseb Autos en `WHATSAPP_PHONE` (solo dígitos; Colombia empieza por `57`) y reinicia el servidor. Sin número configurado el botón se muestra pendiente y no abre un chat equivocado.
- El formulario de contacto registra la solicitud localmente y abre el chat de WhatsApp de Daseb Autos con los datos y el interés preparados. La persona debe pulsar **Enviar** dentro de WhatsApp; el navegador no envía mensajes por su cuenta. El envío automático en segundo plano requiere integrar WhatsApp Business Cloud API y sus credenciales.

## Uso

En el panel inicia sesión, completa marca, modelo, año y precio, selecciona hasta 15 imágenes JPG/PNG/WebP desde una carpeta de tu computador (máximo 8 MB cada una) y cambia estado a **Publicado** para hacer visible la ficha en el catálogo. Los archivos se guardan localmente en `uploads/`; la primera foto queda como portada. La compresión automática y el almacenamiento remoto requieren conectar Supabase Storage. Las consultas de contacto se guardan en el panel. La venta confirmada marca el vehículo como vendido y lo excluye del catálogo disponible. El mensaje de WhatsApp menciona Daseb Autos y omite la URL local; para incluir enlace público configura `PUBLIC_SITE_URL` con el dominio HTTPS real.

## Supabase

La migración inicial está en `supabase/migrations/202612140001_initial.sql`. Para producción se necesitan proyecto Supabase, URL y claves públicas/servidor, configurar Auth y Storage, aplicar migración y conectar el servidor a Supabase. **La ejecución actual usa JSON local, no PostgreSQL ni Supabase.** No se incluyeron claves inventadas. El esquema contempla políticas RLS; debe revisarse con el proyecto real antes de cargar datos personales.

## Módulos y estado real

- Web pública responsive: catálogo, búsqueda por marca/modelo/precio, consulta con consentimiento y contacto de WhatsApp (enlace genérico hasta configurar el número comercial).
- Administración local: autenticación básica de desarrollo, inventario, estados, clientes con deduplicación por teléfono/correo, consultas y registro de ventas.
- Pendiente: almacenamiento remoto de imágenes, roles aplicados en servidor (en local todo usuario autenticado tiene acceso de administración), CRM con asignación/etapas/notas/citas, analítica detallada, reportes exportables, notificaciones, correo, GA4/Search Console.
- No se han construido ni probado aplicaciones Android/iOS. Requieren Expo y configuración EAS, que no están disponibles en este entorno.
- No hay datos de vehículos simulados ni testimonios inventados.

## Variables y producción

No hay variables externas requeridas para el prototipo local. `PORT` permite cambiar el puerto. Antes de producción: migrar datos a PostgreSQL/Supabase, sustituir autenticación por Supabase Auth, configurar autorización RLS, almacenamiento, número de WhatsApp, dominio, correo, política y autorización de tratamiento de datos; habilitar HTTPS, protección de fuerza bruta, gestión de sesiones y copias de seguridad. No existe despliegue configurado. Para tiendas móviles se requieren cuentas Apple Developer/Google Play, identificadores, iconos, credenciales de firma y revisión de las tiendas.
