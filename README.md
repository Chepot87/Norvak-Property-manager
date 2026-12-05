https://chepot87.github.io/Norvak-Property-manager/

# Norvak Property Manager

Aplicación web bilingüe (español e inglés) para administrar alquileres. V1.5 es un prototipo local que inicia sin registros.

## Cómo usar

1. Abre la aplicación en GitHub Pages o `index.html` en el navegador. Usa **Idioma / Language** en el encabezado para cambiar entre Español y English. La preferencia se conserva en este navegador sin modificar los registros.
2. Agrega uno o varios apartamentos. La opción masiva permite numerarlos por edificio o dirección, hasta 250 por operación.
3. Registra contratos e inquilinos y luego pagos por mes de renta.
4. En Contratos, usa Crear documento para preparar un borrador imprimible desde cero o precargar datos de un contrato registrado. El documento no guarda un nuevo contrato ni una firma electrónica. Debe revisarse legalmente antes de firmar.
5. Exporta CSV, imprime recibos de prueba y descarga respaldos JSON.

## Alcance y seguridad

- Inicio vacío para usuarios nuevos. Los registros locales previos se conservan; para borrar datos de prueba anteriores usa Configuración → Borrar todos los registros, previa copia de seguridad.
- Dashboard, búsqueda de apartamentos, contratos, pagos parciales, depósitos, mantenimiento y reportes.
- Alertas de vencimientos dentro de 90 días y atrasos del mes seleccionado. Renta mensual completa sin prorrateo automático ni penalidades.
- Datos en localStorage, sin login, cifrado propio, sincronización, aislamiento de propietarios ni alertas externas. No introducir datos reales hasta implementar seguridad y acceso privado. Respaldos sin cifrado.
- HTML/CSS/JavaScript sin dependencias.

## Próximos pasos

Autenticación y base de datos privada con aislamiento por propietario, documentos privados, historial de auditoría y alertas. Validar flujos completos en dispositivos móviles y escritorio. Revisar requisitos legales de contratos según jurisdicción.

Desarrollado por Norvak Web.
