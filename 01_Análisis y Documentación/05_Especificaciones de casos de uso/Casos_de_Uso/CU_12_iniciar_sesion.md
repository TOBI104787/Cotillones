# Sistema de Gestión para Cotillones

## CU-12 – Iniciar sesión

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-02.

**Precondición:** El usuario no debe tener una sesión iniciada y debe contar con una cuenta registrada.

### Flujo principal

1. El usuario ingresa su nombre de usuario y contraseña.
2. El sistema verifica las credenciales del usuario registrado.
3. El sistema identifica el negocio y los permisos asociados al usuario.
4. El sistema inicia la sesión y habilita las funciones autorizadas.

### Flujos alternativos

**FA1 – Paso 2 – Datos faltantes o credenciales incorrectas**

El sistema informa que no se pudo iniciar sesión. El usuario vuelve al paso 1.

**FA2 – Paso 3 – Acceso no autorizado**

El sistema informa que no se puede habilitar el acceso. El caso finaliza sin iniciar sesión.

**Postcondición:** El usuario tiene la sesión iniciada y puede utilizar las funciones autorizadas.
