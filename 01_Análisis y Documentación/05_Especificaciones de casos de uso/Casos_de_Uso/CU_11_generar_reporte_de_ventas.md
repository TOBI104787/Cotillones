# Sistema de Gestión para Cotillones

## CU-11 – Generar reporte de ventas

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-19.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la fecha inicial y final del período.
2. El sistema valida las fechas.
3. El sistema consulta las ventas del negocio y sus detalles dentro del período, incluyendo ambas fechas.
4. El sistema calcula la cantidad de ventas y la suma de sus totales.
5. El sistema genera y muestra el reporte con el período, los identificadores, fechas, detalles, totales y cantidad de ventas.

### Flujos alternativos

**FA1 – Paso 2 – Período inválido**

El sistema solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 3 – Sin ventas**

El sistema genera un reporte sin ventas, con cantidad y total iguales a cero, e informa que no hay registros en el período.

**Postcondición:** Se genera el reporte de ventas del período. No se modifican los registros de ventas.
