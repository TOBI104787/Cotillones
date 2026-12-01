# Sistema de Gestión para Cotillones

## CU-20 – Consultar stock

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-15.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario busca el producto por su nombre (CU-04).
2. El usuario selecciona el producto que desea consultar.
3. El sistema recupera el stock actual y el stock mínimo establecido.
4. El sistema muestra la cantidad disponible y compara el stock con el mínimo establecido.
5. Si el stock es igual o inferior al mínimo, el sistema muestra una alerta.

### Flujos alternativos

**FA1 – Paso 1 – Producto no encontrado**

El sistema informa que no hay coincidencias. El usuario puede repetir la búsqueda.

**FA2 – Paso 3 – Producto no disponible**

El sistema informa que el producto ya no existe. Se vuelve al paso 1.

**Postcondición:** Se muestra el stock del producto y, cuando corresponde, la alerta de stock mínimo. No se modifican datos.
