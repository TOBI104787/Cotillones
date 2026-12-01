# Sistema de Gestión para Cotillones

## CU-04 – Buscar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-04.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa el nombre o parte del nombre del producto.
2. El sistema busca los productos del negocio que coinciden con los datos ingresados.
3. El sistema muestra los resultados de la búsqueda.

### Flujos alternativos

**FA1 – Paso 2 – Nombre vacío**

El sistema solicita ingresar un nombre. Se vuelve al paso 1.

**FA2 – Paso 3 – Sin coincidencias**

El sistema informa que no se encontraron productos. El usuario puede volver al paso 1 o finalizar la búsqueda.

**Postcondición:** Se muestran los resultados o se informa que no existen coincidencias. No se modifican datos.
