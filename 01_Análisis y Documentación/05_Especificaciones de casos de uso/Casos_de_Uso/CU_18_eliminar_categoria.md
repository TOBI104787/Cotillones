# Sistema de Gestión para Cotillones

## CU-18 – Eliminar categoría

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-07, RF-10.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir una categoría registrada.

### Flujo principal

1. El usuario busca la categoría por su nombre.
2. El sistema muestra las categorías coincidentes.
3. El usuario selecciona la categoría que desea eliminar.
4. El sistema verifica si tiene productos asociados.
5. Si existen productos asociados, el sistema ofrece dejarlos con categoría indeterminada o eliminarlos todos. El usuario selecciona una opción. Si no existen productos, se continúa directamente.
6. El sistema comprueba que la opción seleccionada sea válida; si se eligió eliminar productos, verifica que ninguno esté asociado a ventas. Muestra las consecuencias de la operación y pide confirmación al usuario.
7. El usuario confirma la eliminación.
8. El sistema aplica la opción confirmada y elimina la categoría en una misma transacción. Muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Categoría no encontrada**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 6 – Productos asociados a ventas**

El sistema impide eliminar todos los productos e informa el motivo. El usuario vuelve al paso 5 y puede elegir dejarlos con categoría indeterminada o cancelar.

**FA3 – Paso 8 – Error al guardar**

El sistema revierte los cambios e informa que la categoría no se eliminó.

**Postcondición:** La categoría queda eliminada. Los productos asociados quedan con categoría indeterminada (sin categoría asignada) o se eliminan todos, según la opción confirmada. Se conserva el historial de ventas.
