# Norvak Property Manager

Aplicación web en español para administrar alquileres. V1 es un prototipo local, con datos ficticios solamente.

## Cómo usar

1. Abre `index.html` en un navegador, o publica el repositorio en GitHub Pages (Settings → Pages → Deploy from a branch → main / root).
2. Explora los ejemplos incluidos.
3. En Configuración puedes empezar vacío o restaurar la demostración.
4. Agrega apartamentos, crea contratos y registra pagos por mes de renta. Los depósitos se registran por separado.
5. Exporta reportes CSV, imprime recibos de prueba y descarga respaldos JSON.

## Alcance de V1

- Dashboard, unidades, contratos e inquilinos, pagos parciales, depósitos, mantenimiento y reportes.
- Alertas de vencimiento de contratos dentro de 90 días y atrasos del mes seleccionado.
- Renta mensual completa, sin prorrateo automático ni penalidades. Pagos por período de renta, con fecha de cobro independiente. Los depósitos no cuentan como ingresos de renta.
- Guarda cambios en localStorage del navegador. No hay login, cifrado propio, sincronización ni alertas push. Los archivos de respaldo no están cifrados. No utilizar información real de inquilinos, contratos o pagos hasta implementar autenticación y base de datos privada con controles de acceso.
- Código estático HTML/CSS/JavaScript, sin dependencias ni compilación.

## Próximos pasos

Autenticación y base de datos privada (por ejemplo Supabase con políticas RLS), almacenamiento privado de documentos, historial de auditoría, respaldos y alertas automáticas. Validar todos los flujos en navegadores móviles y escritorio antes de uso real.

Desarrollado por Norvak Web.
