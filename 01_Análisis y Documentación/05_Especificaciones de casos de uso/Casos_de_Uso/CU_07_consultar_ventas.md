# Sistema de Gestión para Cotillones

## CU-07 – Consultar ventas

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-13.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa una fecha o un período de consulta.
2. El sistema verifica que la fecha o el período sean válidos.
3. El sistema consulta las ventas del negocio comprendidas en el período, incluyendo ambas fechas.
4. El sistema muestra las ventas con fecha, identificador y total; permite consultar sus detalles.

### Flujos alternativos

**FA1 – Paso 2 – Fecha o período inválido**

El sistema informa el error y solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 4 – Sin ventas**

El sistema informa que no existen ventas registradas en el período. El usuario puede volver al paso 1 o finalizar.

**Postcondición:** Se muestran las ventas correspondientes, sin modificar los datos registrados.
