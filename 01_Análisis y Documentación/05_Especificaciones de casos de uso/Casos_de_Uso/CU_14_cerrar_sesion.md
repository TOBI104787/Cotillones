# Sistema de Gestión para Cotillones

## CU-14 – Cerrar sesión

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-02.

**Precondición:** El usuario debe tener la sesión iniciada.

### Flujo principal

1. El usuario solicita cerrar sesión.
2. El sistema pide confirmación al usuario.
3. El usuario confirma el cierre.
4. El sistema finaliza la sesión, limpia los datos temporales del carrito y vuelve a la pantalla de inicio de sesión.

### Flujos alternativos

**FA1 – Paso 2 – Carrito con productos pendientes**

El sistema advierte que los productos no confirmados del carrito se descartarán al cerrar sesión. El usuario puede confirmar en el paso 3 o continuar con la sesión.

**Postcondición:** La sesión queda cerrada. Las ventas ya confirmadas permanecen registradas.
