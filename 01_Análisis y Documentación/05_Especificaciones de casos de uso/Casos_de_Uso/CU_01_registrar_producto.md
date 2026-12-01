# Sistema de Gestión para Cotillones

## CU-01 – Registrar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-03, RF-20.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir una categoría del negocio disponible para seleccionar.

### Flujo principal

1. El usuario ingresa el nombre, precio, stock y categoría del producto; puede agregar una imagen. Se utiliza el stock mínimo establecido.
2. El sistema valida que los datos obligatorios estén completos y sean válidos, que el precio sea mayor que cero, que el stock sea un entero no negativo y que la categoría pertenezca al negocio.
3. El sistema muestra los datos ingresados y pide confirmación al usuario.
4. El usuario confirma el registro.
5. El sistema registra el producto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Faltan datos**

El sistema indica los datos faltantes. El usuario completa los datos y se vuelve al paso 2.

**FA2 – Paso 2 – Precio inválido**

1. El sistema informa que el precio ingresado no es válido.
   2. El sistema solicita un precio válido.
   3. El usuario ingresa un precio válido. Se vuelve al paso 2.

**Postcondición:** El producto queda registrado en el negocio con los datos confirmados.
