# Sistema de Gestión para Cotillones

## CU-09 – Consultar gastos

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-17.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa una fecha o un período.
2. El sistema valida la fecha o el período ingresado.
3. El sistema consulta los gastos del negocio comprendidos entre las fechas indicadas, inclusive.
4. El sistema muestra la descripción, fecha y monto de los gastos encontrados.

### Flujos alternativos

**FA1 – Paso 2 – Fecha o período inválido**

El sistema solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 4 – Sin gastos**

El sistema informa que no hay gastos en el período. El usuario puede volver al paso 1 o finalizar.

**Postcondición:** Se muestran los gastos correspondientes, sin modificar los datos registrados.
