# Sistema de Gestión para Cotillones

## CU-08 – Registrar gasto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-16.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la descripción, fecha y monto del gasto.
2. El sistema valida que los datos estén completos, que la fecha sea válida y que el monto sea mayor que cero.
3. El sistema muestra los datos y pide confirmación al usuario.
4. El usuario confirma el registro.
5. El sistema registra el gasto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Faltan datos**

El sistema indica los datos faltantes. El usuario los completa y vuelve al paso 2.

**FA2 – Paso 2 – Fecha o monto inválido**

El sistema informa el error. El usuario corrige los datos y vuelve al paso 2.

**Postcondición:** El gasto queda registrado y asociado al negocio.
