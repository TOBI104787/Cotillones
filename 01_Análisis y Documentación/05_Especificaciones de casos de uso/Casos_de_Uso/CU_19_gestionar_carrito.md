# Sistema de Gestión para Cotillones

## CU-19 – Gestionar carrito

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-11, RF-14.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario busca el producto por su nombre y selecciona el producto que desea agregar, o selecciona un producto ya incluido en el carrito.
2. El usuario indica la cantidad que desea agregar o modificar, o solicita quitar un producto del carrito.
3. El sistema verifica que los productos que se agregan o modifican pertenezcan al negocio y que la cantidad total solicitada por producto sea un entero positivo y no supere el stock disponible. Si se solicita quitar un producto, verifica que esté incluido.
4. El sistema actualiza los productos y cantidades del carrito, calcula los subtotales y el total.
5. El sistema muestra el carrito actualizado. El usuario puede continuar desde el paso 1 o finalizar la preparación.

### Flujos alternativos

**FA1 – Paso 1 – Producto no encontrado**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 3 – Cantidad inválida o stock insuficiente**

El sistema informa el error sin modificar el carrito. El usuario corrige la cantidad en el paso 2.

**FA3 – Paso 3 – Producto no disponible**

El sistema informa que el producto no está disponible y solicita seleccionar otro producto. Se vuelve al paso 1.

**Postcondición:** El carrito queda actualizado temporalmente. El stock no se descuenta hasta confirmar la venta (CU-06).
