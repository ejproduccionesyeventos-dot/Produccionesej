# EJ Productora Eventos — Sistema de Gestión

Sistema de gestión logística, de inventario y contable para EJ Productora Eventos
(alquiler de sonido, pantallas, luces y estructuras para eventos). Es una
aplicación web de un solo archivo (`index.html`), sin backend ni build:
HTML + CSS + JavaScript vanilla.

## Módulos

- **Panel general**: corte mensual con ganancia bruta, gastos, ganancia neta
  y desglose de gastos por categoría.
- **Calendario de disponibilidad**: agenda de eventos por fecha, con tipo de
  acuerdo de pago (facturación completa, cuenta de cobro, con abono).
- **Inventario de equipos**: por cantidades (ej. 6 cabinas line array), con
  disponibilidad calculada automáticamente según las reservas activas y las
  unidades marcadas en mantenimiento.
- **Clientes**: ficha con datos de contacto.
- **Cotizaciones**: generación en PDF/impresión, conversión directa a factura.
- **Facturación y cuentas por cobrar**: facturas y cuentas de cobro en PDF,
  registro de abonos, saldo pendiente.
- **Gastos**: por categoría, alimenta el cálculo de ganancia neta.
- **Configuración**: datos de la empresa, logo, notas por defecto.

## Cómo usarlo

Simplemente abre `index.html` en un navegador. No requiere instalación,
servidor ni conexión a base de datos: los datos se guardan en el
`localStorage` del navegador donde lo abras.

> ⚠️ Como los datos se guardan en el navegador, si lo usas desde varios
> computadores o lo publicas en GitHub Pages para varias personas, **cada
> quien tendrá su propia copia de los datos** (no se sincronizan entre sí).
> Si necesitas que todo el equipo vea la misma información en tiempo real,
> este sistema se puede migrar a una base de datos en la nube (Supabase).

## Publicar con GitHub Pages (opcional)

1. Crea un repositorio en GitHub y sube este archivo `index.html` (y este
   `README.md`) a la rama `main`.
2. Ve a **Settings → Pages**, selecciona la rama `main` y la carpeta `/root`.
3. GitHub te dará una URL pública (`https://tuusuario.github.io/turepo/`)
   donde cualquiera puede usar el sistema desde su navegador.

## Respaldo de datos

Desde la pestaña **Configuración → Datos y respaldo** puedes exportar toda
la información (inventario, clientes, reservas, facturas, gastos) a un
archivo `.json` como copia de seguridad.

## Créditos

Hecho para **EJ Productora Eventos** — Cartagena, Colombia.
