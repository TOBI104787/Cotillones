# Sistema de Gestión para Cotillones

## CU-06 – Registrar venta

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-11, RF-12, RF-14, RF-15.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. El carrito debe contener al menos un producto.

### Flujo principal

1. El usuario solicita registrar la venta a partir del carrito (CU-19).
2. El sistema verifica las cantidades, el stock disponible y los datos de los productos del negocio.
3. El sistema calcula los subtotales y el total de la venta, muestra el detalle y pide confirmación al usuario.
4. El usuario confirma la venta.
5. El sistema vuelve a verificar el stock total solicitado por producto y registra la venta con su fecha, usuario, total y detalles; descuenta las cantidades vendidas en una única transacción.
6. El sistema muestra la confirmación de la venta, vacía el carrito e informa si algún producto alcanza o queda por debajo del stock mínimo.

### Flujos alternativos

**FA1 – Paso 2 – Stock insuficiente o producto no disponible**

El sistema identifica los productos afectados. El usuario corrige el carrito (CU-19) y vuelve al paso 1.

**FA2 – Paso 5 – Stock modificado antes de confirmar**

El sistema informa que el stock ya no es suficiente, no registra la venta ni descuenta unidades y devuelve el carrito para su corrección (CU-19). Se vuelve al paso 1.

**FA3 – Paso 5 – Error al guardar**

El sistema revierte la transacción e informa que no se registró la venta. El carrito se conserva para corregir o reintentar la operación.

**Postcondición:** La venta y sus detalles quedan registrados, con nombre y precio unitario históricos de cada producto. El stock queda actualizado y el carrito vacío.
