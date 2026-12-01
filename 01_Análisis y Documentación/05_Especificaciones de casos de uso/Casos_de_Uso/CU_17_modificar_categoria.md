# Sistema de Gestión para Cotillones

## CU-17 – Modificar categoría

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-10.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir una categoría registrada.

### Flujo principal

1. El usuario busca la categoría por su nombre.
2. El sistema muestra las categorías coincidentes.
3. El usuario selecciona la categoría que desea modificar.
4. El sistema muestra los datos actuales.
5. El usuario selecciona los datos que desea modificar (nombre o imagen) e ingresa los nuevos valores.
6. El sistema valida los datos, muestra los cambios y pide confirmación al usuario.
7. El usuario confirma la modificación.
8. El sistema actualiza únicamente los datos seleccionados y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Categoría no encontrada**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 6 – Datos inválidos o nombre duplicado**

El sistema indica el error. El usuario corrige los datos y vuelve al paso 5.

**Postcondición:** Los datos seleccionados de la categoría quedan modificados. Los productos asociados conservan su relación con ella.
