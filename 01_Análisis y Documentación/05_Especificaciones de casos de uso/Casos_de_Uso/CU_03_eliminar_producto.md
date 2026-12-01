# Sistema de Gestión para Cotillones

## CU-03 – Eliminar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-07.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca el producto por su nombre.
2. El sistema muestra los productos encontrados.
3. El usuario selecciona el producto que desea eliminar.
4. El sistema comprueba que el producto no esté asociado a ninguna venta, muestra el producto seleccionado y pide confirmación.
5. El usuario confirma la eliminación.
6. El sistema elimina el producto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Producto no encontrado**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 4 – Producto asociado a ventas**

El sistema informa que no puede eliminar el producto porque está asociado a ventas. El caso finaliza sin eliminarlo.

**Postcondición:** El producto seleccionado queda eliminado si no está asociado a ventas.
