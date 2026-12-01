# Sistema de Gestión para Cotillones

## CU-05 – Registrar categoría

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-08.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa el nombre de la categoría y, si corresponde, una imagen.
2. El sistema valida los datos y comprueba que no exista una categoría con el mismo nombre en el negocio.
3. El sistema muestra los datos y pide confirmación al usuario.
4. El usuario confirma el registro.
5. El sistema registra la categoría y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Datos faltantes o inválidos**

El sistema indica los datos que deben corregirse. Se vuelve al paso 1.

**FA2 – Paso 2 – Categoría existente**

El sistema informa que ya existe una categoría con ese nombre. Se vuelve al paso 1.

**Postcondición:** La categoría queda registrada y asociada al negocio.
