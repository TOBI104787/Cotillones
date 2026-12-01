# Especificaciones de casos de uso

## Sistema de Gestión para Cotillones

**Actor principal:** Empleado o responsable del negocio.

Los códigos CU conservan la numeración de los primeros once casos de uso y se amplían con las funciones incorporadas al sistema. Los códigos RF corresponden a la numeración de los 20 requerimientos funcionales actualizados.

## Condiciones generales

- El usuario debe tener la sesión iniciada para realizar las operaciones protegidas y contar con los permisos correspondientes. Iniciar sesión y registrar una cuenta tienen precondiciones propias.
- Las consultas y modificaciones se limitan a los datos del negocio asociado al usuario.
- Si el usuario no confirma una operación de registro, modificación o eliminación, no se guardan los cambios. Si ocurre un error de almacenamiento, se informa el error y se conservan los datos anteriores a la operación. Estas condiciones se aplican de forma general, sin agregar FA3 ni FA4 al caso 1.
- Los flujos alternativos indican el paso del flujo principal en el que ocurren. Las postcondiciones describen el resultado exitoso; si la operación se cancela o falla, no se aplica el cambio solicitado.
- En el caso 1, otras validaciones de formato, stock o categoría que no corresponden a FA1 ni FA2 impiden avanzar hasta que los datos sean válidos (paso 2), sin incorporar los flujos alternativos eliminados por el docente.
- El sistema utiliza MariaDB para conservar los datos y mantener la integridad de las operaciones.

## Índice

- CU-01 – Registrar producto
- CU-02 – Modificar producto
- CU-03 – Eliminar producto
- CU-04 – Buscar producto
- CU-05 – Registrar categoría
- CU-06 – Registrar venta
- CU-07 – Consultar ventas
- CU-08 – Registrar gasto
- CU-09 – Consultar gastos
- CU-10 – Generar resumen de ingresos y egresos
- CU-11 – Generar reporte de ventas
- CU-12 – Iniciar sesión
- CU-13 – Registrar usuario
- CU-14 – Cerrar sesión
- CU-15 – Consultar información de producto
- CU-16 – Buscar categoría
- CU-17 – Modificar categoría
- CU-18 – Eliminar categoría
- CU-19 – Gestionar carrito
- CU-20 – Consultar stock

## Decisiones pendientes de definición

- Política de registro de usuarios: quién autoriza las altas y asigna permisos a administradores y trabajadores. No se exige una sesión iniciada para el alta hasta definir esa política; el usuario no podrá asignarse privilegios por su cuenta.
- Configuración del stock mínimo: debe definirse cómo se establece su valor. La edición de ese campo en CU-02 se propone si se configura por producto; el diccionario ya incluye el atributo.
- Se propone descartar el carrito no confirmado al cerrar sesión, previa advertencia (CU-14), y mantenerlo temporalmente durante la sesión.
- Se utiliza la categoría indeterminada como ausencia de categoría (`id_categoria` nulo), conforme al diccionario de datos. En CU-01 se conserva la selección de categoría para registrar productos nuevos; la ausencia de categoría se admite al eliminarla o si se habilita su selección en la modificación.
- El botón «Actualizar base de datos» no tiene un caso de uso definitivo porque todavía no se especificó su función.
- Los reportes se muestran en pantalla; la exportación no está definida como requerimiento.
- El requisito de alerta de stock se cubre en CU-06, CU-15 y CU-20. No se trata como una acción independiente del usuario.
- Las especificaciones constituyen una actualización a partir de los requerimientos y el diccionario de datos; no son una transcripción literal de las versiones originales.
