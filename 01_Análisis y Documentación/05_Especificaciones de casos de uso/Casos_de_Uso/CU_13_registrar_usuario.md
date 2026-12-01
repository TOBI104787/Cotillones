# Sistema de Gestión para Cotillones

## CU-13 – Registrar usuario

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-01.

**Precondición:** Debe existir un negocio registrado y el solicitante debe cumplir la política de alta de usuarios del negocio.

### Flujo principal

1. El usuario ingresa DNI, nombre, apellido, correo electrónico, teléfono, nombre de usuario y contraseña; identifica el negocio correspondiente.
2. El sistema valida los datos obligatorios, la existencia del negocio y que el nombre de usuario no esté registrado.
3. El sistema verifica la autorización para el alta y determina el tipo de usuario según la política definida; muestra los datos no sensibles y pide confirmación.
4. El usuario confirma el registro.
5. El sistema guarda los datos del usuario y el hash de la contraseña, y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Datos faltantes o inválidos**

El sistema indica los campos que deben corregirse. Se vuelve al paso 1.

**FA2 – Paso 2 – Nombre de usuario existente**

El sistema solicita otro nombre de usuario. Se vuelve al paso 1.

**FA3 – Paso 3 – Alta no autorizada**

El sistema informa que no se puede registrar el usuario. El caso finaliza sin crear la cuenta.

**Postcondición:** El usuario queda registrado y asociado al negocio con los permisos que correspondan. No se inicia una sesión automáticamente.
