# Sistema de Gestión para Cotillones

## CU-15 – Consultar información de producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-05, RF-15.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca un producto por su nombre (CU-04).
2. El usuario selecciona un producto de los resultados.
3. El sistema recupera los datos actuales del producto.
4. El sistema muestra el nombre, precio, stock, categoría, stock mínimo e imagen si existe, e indica si el stock es igual o inferior al mínimo.

### Flujos alternativos

**FA1 – Paso 1 – Producto no encontrado**

El sistema informa que no hay coincidencias. El usuario puede repetir la búsqueda.

**FA2 – Paso 3 – Producto no disponible**

El sistema informa que el producto ya no existe. Se vuelve al paso 1.

**Postcondición:** Se muestran los datos actuales del producto sin modificarlos.
