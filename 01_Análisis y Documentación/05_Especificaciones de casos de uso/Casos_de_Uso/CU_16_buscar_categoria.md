# Sistema de Gestión para Cotillones

## CU-16 – Buscar categoría

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-09.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa el nombre o parte del nombre de una categoría.
2. El sistema busca las categorías del negocio que coinciden con los datos ingresados.
3. El sistema muestra los resultados de la búsqueda.

### Flujos alternativos

**FA1 – Paso 2 – Nombre vacío**

El sistema solicita ingresar un nombre. Se vuelve al paso 1.

**FA2 – Paso 3 – Sin coincidencias**

El sistema informa que no se encontraron categorías. El usuario puede volver al paso 1 o finalizar.

**Postcondición:** Se muestran las categorías coincidentes sin modificar sus datos.
