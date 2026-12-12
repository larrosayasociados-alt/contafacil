# ContaFácil - Portal de Facturas para Gestorías

Aplicación para que la gestoría **Euroaye / Sandra Romero** ofrezca a sus clientes un portal donde subir fotos o archivos de facturas. 

Las facturas se agrupan y se envían automáticamente una vez por semana a la gestoría.

## Características

- **Panel de control** para la gestoría: dar de alta clientes (nombre, email, teléfono).
- Al dar de alta, se genera un **enlace único** que se envía al cliente.
- **Portal del cliente**: carga de facturas (fotos/PDF) desde el móvil o PC.
- Envío semanal automático de todas las facturas nuevas a la gestoría.

## Demo actual

La versión desplegada funciona en **modo demo** (datos en localStorage del navegador). Credenciales:

- Email: `admin@euroaye.com`
- Contraseña: `ContaFacil2026`

## Producción (recomendado)

Para ofrecerla de forma real a la gestoría y sus clientes se recomienda conectar **Supabase** (gratuito):

1. Crear proyecto en [supabase.com](https://supabase.com)
2. Crear tablas `clients` e `invoices`
3. Activar Storage para los archivos de facturas
4. Configurar variables de entorno en Netlify
5. Sustituir la lógica de localStorage por llamadas a Supabase
6. Usar Netlify Scheduled Functions + Resend/SendGrid para el email semanal

## Despliegue

Sitio Netlify: https://contafacil-ptzk.netlify.app  
Repositorio: https://github.com/larrosayasociados-alt/contafacil
