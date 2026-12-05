https://chepot87.github.io/Norvak-Property-manager/

# Norvak Property Manager

Aplicación web en español para administrar alquileres. V1.4 inicia sin registros y ofrece modo local o cuenta con sincronización mediante M-Stash.

## Cómo usar

1. Abre la aplicación en GitHub Pages o `index.html` en el navegador.
2. Para usar varios dispositivos, entra en **Iniciar sesión / Cuenta** con la misma cuenta en cada uno. El portafolio local se conserva aparte. Para llevarlo a una cuenta, descarga su respaldo JSON en modo local e impórtalo desde Configuración en la cuenta de destino. La importación reemplaza sus registros.
3. Agrega uno o varios apartamentos. La opción masiva permite numerarlos por edificio o dirección, hasta 250 por operación.
4. Registra contratos e inquilinos y luego pagos por mes de renta.
5. En Contratos, usa Crear documento para preparar un borrador imprimible desde cero o precargar datos de un contrato registrado. El documento no guarda un nuevo contrato ni una firma electrónica. Debe revisarse legalmente antes de firmar.
6. Exporta CSV, imprime recibos de prueba y descarga respaldos JSON.

## Alcance y seguridad

- Inicio vacío para usuarios nuevos. Los registros locales previos se conservan; para borrar datos de prueba anteriores usa Configuración → Borrar todos los registros, previa copia de seguridad.
- Dashboard, búsqueda de apartamentos, contratos, pagos parciales, depósitos, mantenimiento y reportes.
- Alertas de vencimientos dentro de 90 días y atrasos del mes seleccionado. Renta mensual completa sin prorrateo automático ni penalidades.
- M-Stash almacena el portafolio de cada cuenta como un registro personal privado. Los cambios pendientes y los respaldos locales se conservan sin cifrado propio. Usa datos ficticios durante las pruebas.
- El administrador de la app M-Stash debe autorizar el origen exacto `https://chepot87.github.io` en **Allowed browser origins**. El navegador usa la clave publicable de la integración.
- Espera el estado **Al día con M-Stash** antes de pasar al otro dispositivo. Si ya estaba abierto, usa **Configuración → Sincronizar ahora**. Evita editar el mismo portafolio simultáneamente en dos dispositivos.

## Próximos pasos

Validar la sincronización con cuentas de prueba del despliegue. Documentos privados, historial de auditoría y alertas. Validar flujos completos en dispositivos móviles y escritorio. Revisar requisitos legales de contratos según jurisdicción.

Desarrollado por Norvak Web.
