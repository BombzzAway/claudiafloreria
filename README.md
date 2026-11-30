# Claudia · Flores y Eventos — Panel administrativo

Plataforma web de Florería Claudia y su submarca Floresser: pedidos, agenda, eventos, cotizaciones y contratos, impresión de tarjetas, compras, salarios, gastos y finanzas.

- **Frontend:** HTML, CSS y JavaScript (módulos ES), sin compilación. Se publica tal cual en GitHub Pages.
- **Base de datos:** Supabase (proyecto *Claudia- Flores y Eventos*). Ya tiene creadas las tablas, la seguridad por roles (RLS), el almacenamiento de fotos y la función `admin-users`.

## Estructura

```
index.html
css/styles.css        Sistema de diseño
css/print.css         Tarjetas, hoja de armado, comandas, cotización y contrato
js/config.js          URL y clave publicable de Supabase
js/app.js             Login, navegación por rol, búsqueda global, enrutador
js/db.js · store.js   Acceso a datos y estado de la sesión
js/demo.js            Modo demostración (abrir con ?demo)
js/charts.js          Gráficos SVG propios
js/modules/*.js       Un archivo por módulo
js/telegram.js        Conexión del bot y vinculación de cuentas
supabase/schema.sql   Esquema completo (ya aplicado; sirve como respaldo)
supabase/telegram.sql Tablas, alertas y resúmenes del bot (ya aplicado)
supabase/functions/admin-users/index.ts    Alta y baja de colaboradores (ya publicada)
supabase/functions/telegram-bot/index.ts   Bot de Telegram (ya publicada)
.github/workflows/keepalive.yml            Mantiene activo Supabase (cada 3 días)
```

## Publicar en GitHub Pages

1. Crea un repositorio (puede ser privado si tu plan lo permite) y sube el contenido de esta carpeta a la raíz.
2. Ve a **Settings → Pages → Build and deployment**, elige *Deploy from a branch*, la rama `main` y la carpeta `/ (root)`.
3. En unos minutos tendrás la URL, por ejemplo `https://tu-usuario.github.io/claudia/`.

## Primer acceso (una sola vez)

1. En Supabase ve a **Authentication → URL Configuration** y pon la URL de GitHub Pages como *Site URL*. Así funcionan los correos de recuperación de contraseña.
2. Abre la plataforma, entra en **"Primera vez: crear cuenta"** y regístrate. **La primera cuenta creada es automáticamente la del administrador.**
   - Si Supabase tiene activada la confirmación por correo, confirma desde tu bandeja y luego inicia sesión.
3. Como administrador, entra a **Equipo → Nuevo colaborador** y crea las cuentas de Raúl y Mario. Desde ahí defines qué módulos puede ver cada uno.
4. Completa **Ajustes**: NIT, dirección, datos de pago y link del CRM de Floresser.
5. Recomendado: en **Authentication → Providers → Email**, desactiva *Allow new users to sign up* una vez creado tu usuario. Las cuentas nuevas se crean desde Equipo.

## Roles y seguridad

| Módulo | Administrador | Diseñador |
|---|---|---|
| Inicio, Agenda, Pedidos, Eventos, Cotizaciones, Impresión, Productos, Floresser | ✓ | ✓ (configurable por persona) |
| Compras | ✓ | Solo si se le habilita |
| Finanzas, Salarios y gastos, Equipo, Ajustes | ✓ | ✗ |

Las restricciones se aplican **en la base de datos** (Row Level Security), no solo en la pantalla. Un diseñador no puede leer gastos ni compras aunque lo intente desde otra herramienta. Solo el administrador puede eliminar pedidos, eventos y cotizaciones.

## Modo demostración

Agrega `?demo` a la URL (por ejemplo `.../claudia/?demo`) para recorrer la plataforma con datos de ejemplo guardados solo en tu navegador. No toca la base de datos real.

## Bot de Telegram

**Conectar (una vez, administrador):**
1. En Telegram abre **@BotFather**, envía `/newbot`, elige un nombre y un usuario terminado en `bot`.
2. Copia el token y pégalo en **Ajustes → Integraciones → Bot de Telegram → Conectar**. La plataforma configura sola el webhook, los comandos y la descripción del bot.

**Vincular cada cuenta:** cada persona toca el ícono de Telegram junto a su nombre (abajo a la izquierda) → **Vincular** → **Iniciar** en el chat.

**Qué hace:**
- `/hoy`, `/manana`, `/mios`, `/semana`, `/buscar nombre` y `/p1023` para ver un pedido.
- Botones en cada pedido para pasar a *En armado*, *Enviado* o *Entregado*, y para **tomar** un pedido sin asignar.
- `/nuevo` registra un pedido en 5 pasos. También basta con **pegar** la respuesta del cliente de WhatsApp.
- Alertas automáticas: nuevo pedido (a todo el equipo, excepto quien lo registró), asignación y cancelación (al diseñador).
- Resúmenes automáticos a las **07:30** (pedidos del día) y **19:00** (adelanto de mañana), con avisos de eventos y días de armado.
- Cada persona elige sus alertas con `/alertas` o desde la plataforma. Los montos de ventas solo los ve el administrador.

## Mantener Supabase activo

El plan gratuito de Supabase pausa el proyecto tras unos 7 días sin actividad. El archivo `.github/workflows/keepalive.yml` hace una consulta mínima cada 3 días. Para activarlo basta con que esté en el repositorio. Puedes ejecutarlo a mano en **Actions → Mantener Supabase activo → Run workflow**.

> Nota: GitHub desactiva las tareas programadas de repositorios sin cambios durante 60 días. Si eso ocurre, te enviará un correo y se reactiva con un clic en la pestaña Actions.

## Próximas etapas

- Sincronización con el CRM de Floresser en Airtable.
- Plantilla de cotización basada en el ejemplo de la florería.
- Ajuste de las tarjetas según la medida y foto de las tarjetas físicas.
