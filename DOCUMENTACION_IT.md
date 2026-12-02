# Agenda de Capacitación — Documento de entrega para IT

Aplicación web del departamento de Capacitación y Desarrollo (Coca-Cola FEMSA Venezuela) para gestionar eventos formativos: postulación por enlace público, control de cupos, lista de espera, confirmación por correo, asistencia por QR, headcount, instructores/salas y asistente de IA.

Estado: **prototipo funcional (proyecto de pasantía)**. Hoy corre con datos ficticios y servicios externos de cuentas personales. Este documento lista lo que IT debe revisar y decidir antes de ponerlo en producción.

## 1. Arquitectura

| Capa | Tecnología | Ubicación |
|---|---|---|
| Frontend | HTML/CSS/JS sin framework, sitio estático | `public/` |
| Base de datos y autenticación | Supabase (PostgreSQL, Auth, RLS) | `supabase/migrations/` (001–007, en orden) |
| Lógica de servidor | 3 Edge Functions (Deno/TypeScript) | `supabase/functions/` |
| Correo | Resend (API) | `enviar-confirmacion` |
| Asistente de IA | Google Gemini (API) | `asistente-ia` |
| Hosting previsto | Cloudflare Pages (cualquier hosting estático sirve) | — |

Edge Functions:
- `enviar-confirmacion`: envía correo con QR. Secretos: `RESEND_API_KEY`, `SITE_URL`.
- `gestionar-usuarios`: alta/gestión de usuarios del equipo (usa `service_role`; solo administradores).
- `asistente-ia`: consulta a Gemini. Secretos: `GEMINI_API_KEY`, opcional `GEMINI_MODEL`.

Dependencias de terceros cargadas por CDN en el navegador (jsDelivr): `@supabase/supabase-js@2.45.4` y `qrcode-generator@1.4.4`. Si la red corporativa bloquea CDNs, deben alojarse localmente.

## 2. Seguridad (puntos para la revisión de IT)

- **Cupos y reglas en la base de datos**, no en el navegador: función `postularse` atómica + disparador anti sobrecupo.
- **RLS activo**: el público anónimo no lee postulaciones; solo ejecuta funciones concretas (`evento_publico`, `postularse`, `obtener_postulacion`). El equipo autenticado gestiona el resto; roles y permisos en migración 006.
- **Clave `anon`** en `public/js/config.js`: es pública por diseño. **Debe reemplazarse por la del proyecto de producción.**
- **Secretos** (`service_role`, `RESEND_API_KEY`, `GEMINI_API_KEY`, token de Supabase) solo como secretos de Supabase / variables del servicio; nunca en el repositorio. `.env.local` está en `.gitignore` y no consta en el historial de git.
- **Datos personales**: nombres, correos, áreas y cargos de colaboradores (tabla `headcount`, postulaciones). Hoy son ficticios; en producción se requiere revisión de privacidad/RRHH y definir retención.
- El asistente de IA envía texto a Google (Gemini): IT debe aprobar o desactivar ese envío de datos a un tercero.

## 3. Pendientes antes de producción

1. **Cuentas corporativas**: crear proyecto Supabase, Resend y Gemini bajo cuentas de la empresa (hoy son de la pasante). Rotar todas las claves actuales.
2. **Dominio de correo**: Resend usa el remitente de pruebas `onboarding@resend.dev` (solo envía a la cuenta propietaria). Verificar dominio corporativo y cambiar `REMITENTE` en `enviar-confirmacion/index.ts` (o usar el SMTP/servicio de correo aprobado por IT).
3. **Headcount real**: cargar la nómina real (importar CSV desde `headcount.html`) y **no** ejecutar `supabase/seed_demo.sql` en producción.
4. **Usuarios del equipo**: crear administradores reales en Supabase Auth y asignar roles desde `usuarios.html`.
5. **Hosting y dominio**: publicar `public/` en el hosting aprobado; definir `SITE_URL` con la URL final (los enlaces de los correos dependen de ello).
6. **Región/residencia de datos y respaldos**: definir plan de Supabase, backups y ubicación de datos según la política de IT.
7. **Autenticación**: evaluar SSO corporativo (hoy es correo/contraseña de Supabase Auth) y política de contraseñas/MFA.
8. **Pruebas y auditoría**: no hay pruebas automatizadas; recomendable pentest/revisión de RLS y de las Edge Functions.

## 4. Puesta en marcha (resumen)

1. Crear proyecto Supabase; ejecutar en orden `supabase/migrations/001…007`.
2. Crear usuarios del equipo en *Authentication → Users*.
3. Desplegar las tres funciones y definir secretos:
   `supabase secrets set RESEND_API_KEY=… SITE_URL=https://… GEMINI_API_KEY=…`
4. Editar `public/js/config.js` con la URL y la clave `anon` del proyecto.
5. Publicar `public/` como sitio estático. Local: `cd public && python3 -m http.server 8000`.

Detalle funcional y decisiones de diseño: `README.md`. Diseño original: `Agenda_de_Capacitacion_Documento_de_Diseno_v2.docx`.

## 5. Limitaciones conocidas

Sin recordatorios automáticos, sin WhatsApp, sin integración con sistemas internos (SAP/RRHH), sin detección de choques de horario entre salas, sin pruebas automatizadas.

## 6. Contacto y traspaso

Autora: Camila Sandoval (pasante, Capacitación y Desarrollo). Repositorio: https://github.com/ccsandoval23-jpg/agenda-capacitacion — **transferir la propiedad del repositorio a una cuenta/organización de la empresa**.
