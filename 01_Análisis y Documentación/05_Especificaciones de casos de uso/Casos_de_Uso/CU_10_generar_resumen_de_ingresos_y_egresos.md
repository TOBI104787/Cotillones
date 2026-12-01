# Sistema de Gestión para Cotillones

## CU-10 – Generar resumen de ingresos y egresos

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-18.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la fecha inicial y final del período.
2. El sistema valida las fechas.
3. El sistema consulta las ventas confirmadas y los gastos registrados del negocio dentro del período, incluyendo ambas fechas.
4. El sistema suma los importes de ventas para obtener los ingresos y los montos de gastos para obtener los egresos.
5. El sistema calcula el balance restando los egresos a los ingresos.
6. El sistema muestra el período, los ingresos, los egresos y el balance.

### Flujos alternativos

**FA1 – Paso 2 – Período inválido**

El sistema informa el error. El usuario corrige las fechas y vuelve al paso 1.

**FA2 – Paso 3 – Sin registros de ventas o gastos**

El sistema utiliza cero para el importe que no tiene registros y continúa en el paso 4.

**Postcondición:** Se genera y muestra el resumen del período sin modificar ventas ni gastos.
