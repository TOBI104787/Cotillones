# Sistema de Gestión para Cotillones

## CU-02 – Modificar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-04, RF-06, RF-20.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca el producto por su nombre.
2. El sistema muestra los productos que coinciden con la búsqueda.
3. El usuario selecciona el producto que desea modificar.
4. El sistema muestra los datos actuales del producto.
5. El usuario selecciona los datos que desea modificar (nombre, precio, stock, categoría, imagen o stock mínimo, según la configuración disponible) e ingresa los nuevos valores.
6. El sistema valida los datos modificados, muestra los cambios y pide confirmación al usuario.
7. El usuario confirma la modificación.
8. El sistema modifica únicamente los datos seleccionados y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Producto no encontrado**

El sistema informa que no hay coincidencias. El usuario vuelve al paso 1.

**FA2 – Paso 6 – Datos inválidos**

El sistema indica los datos inválidos. El usuario corrige los valores en el paso 5.

**Postcondición:** Los datos seleccionados quedan modificados. Se conservan el identificador del producto y los datos históricos de ventas.
