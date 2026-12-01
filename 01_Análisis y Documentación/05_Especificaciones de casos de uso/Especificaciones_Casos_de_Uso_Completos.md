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

## CU-01 – Registrar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-03, RF-20.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir una categoría del negocio disponible para seleccionar.

### Flujo principal

1. El usuario ingresa el nombre, precio, stock y categoría del producto; puede agregar una imagen. Se utiliza el stock mínimo establecido.
2. El sistema valida que los datos obligatorios estén completos y sean válidos, que el precio sea mayor que cero, que el stock sea un entero no negativo y que la categoría pertenezca al negocio.
3. El sistema muestra los datos ingresados y pide confirmación al usuario.
4. El usuario confirma el registro.
5. El sistema registra el producto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Faltan datos**

El sistema indica los datos faltantes. El usuario completa los datos y se vuelve al paso 2.

**FA2 – Paso 2 – Precio inválido**

1. El sistema informa que el precio ingresado no es válido.
   2. El sistema solicita un precio válido.
   3. El usuario ingresa un precio válido. Se vuelve al paso 2.

**Postcondición:** El producto queda registrado en el negocio con los datos confirmados.

---

## CU-02 – Modificar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-04, RF-06, RF-20.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca el producto por su nombre.
2. El sistema muestra los productos que coinciden con la búsqueda.
3. El usuario selecciona el producto que desea modificar.
4. El sistema muestra los datos actuales del producto.
5. El usuario selecciona los datos que desea modificar (nombre, precio, stock, categoría, imagen o stock mínimo, según la configuración disponible) e ingresa los nuevos valores.
6. El sistema valida los datos modificados, muestra los cambios y pide confirmación al usuario.
7. El usuario confirma la modificación.
8. El sistema modifica únicamente los datos seleccionados y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Producto no encontrado**

El sistema informa que no hay coincidencias. El usuario vuelve al paso 1.

**FA2 – Paso 6 – Datos inválidos**

El sistema indica los datos inválidos. El usuario corrige los valores en el paso 5.

**Postcondición:** Los datos seleccionados quedan modificados. Se conservan el identificador del producto y los datos históricos de ventas.

---

## CU-03 – Eliminar producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-07.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca el producto por su nombre.
2. El sistema muestra los productos encontrados.
3. El usuario selecciona el producto que desea eliminar.
4. El sistema comprueba que el producto no esté asociado a ninguna venta, muestra el producto seleccionado y pide confirmación.
5. El usuario confirma la eliminación.
6. El sistema elimina el producto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Producto no encontrado**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 4 – Producto asociado a ventas**

El sistema informa que no puede eliminar el producto porque está asociado a ventas. El caso finaliza sin eliminarlo.

**Postcondición:** El producto seleccionado queda eliminado si no está asociado a ventas.

---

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

---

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

---

## CU-06 – Registrar venta

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-11, RF-12, RF-14, RF-15.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. El carrito debe contener al menos un producto.

### Flujo principal

1. El usuario solicita registrar la venta a partir del carrito (CU-19).
2. El sistema verifica las cantidades, el stock disponible y los datos de los productos del negocio.
3. El sistema calcula los subtotales y el total de la venta, muestra el detalle y pide confirmación al usuario.
4. El usuario confirma la venta.
5. El sistema vuelve a verificar el stock total solicitado por producto y registra la venta con su fecha, usuario, total y detalles; descuenta las cantidades vendidas en una única transacción.
6. El sistema muestra la confirmación de la venta, vacía el carrito e informa si algún producto alcanza o queda por debajo del stock mínimo.

### Flujos alternativos

**FA1 – Paso 2 – Stock insuficiente o producto no disponible**

El sistema identifica los productos afectados. El usuario corrige el carrito (CU-19) y vuelve al paso 1.

**FA2 – Paso 5 – Stock modificado antes de confirmar**

El sistema informa que el stock ya no es suficiente, no registra la venta ni descuenta unidades y devuelve el carrito para su corrección (CU-19). Se vuelve al paso 1.

**FA3 – Paso 5 – Error al guardar**

El sistema revierte la transacción e informa que no se registró la venta. El carrito se conserva para corregir o reintentar la operación.

**Postcondición:** La venta y sus detalles quedan registrados, con nombre y precio unitario históricos de cada producto. El stock queda actualizado y el carrito vacío.

---

## CU-07 – Consultar ventas

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-13.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa una fecha o un período de consulta.
2. El sistema verifica que la fecha o el período sean válidos.
3. El sistema consulta las ventas del negocio comprendidas en el período, incluyendo ambas fechas.
4. El sistema muestra las ventas con fecha, identificador y total; permite consultar sus detalles.

### Flujos alternativos

**FA1 – Paso 2 – Fecha o período inválido**

El sistema informa el error y solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 4 – Sin ventas**

El sistema informa que no existen ventas registradas en el período. El usuario puede volver al paso 1 o finalizar.

**Postcondición:** Se muestran las ventas correspondientes, sin modificar los datos registrados.

---

## CU-08 – Registrar gasto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-16.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la descripción, fecha y monto del gasto.
2. El sistema valida que los datos estén completos, que la fecha sea válida y que el monto sea mayor que cero.
3. El sistema muestra los datos y pide confirmación al usuario.
4. El usuario confirma el registro.
5. El sistema registra el gasto y muestra un mensaje de confirmación.

### Flujos alternativos

**FA1 – Paso 2 – Faltan datos**

El sistema indica los datos faltantes. El usuario los completa y vuelve al paso 2.

**FA2 – Paso 2 – Fecha o monto inválido**

El sistema informa el error. El usuario corrige los datos y vuelve al paso 2.

**Postcondición:** El gasto queda registrado y asociado al negocio.

---

## CU-09 – Consultar gastos

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-17.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa una fecha o un período.
2. El sistema valida la fecha o el período ingresado.
3. El sistema consulta los gastos del negocio comprendidos entre las fechas indicadas, inclusive.
4. El sistema muestra la descripción, fecha y monto de los gastos encontrados.

### Flujos alternativos

**FA1 – Paso 2 – Fecha o período inválido**

El sistema solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 4 – Sin gastos**

El sistema informa que no hay gastos en el período. El usuario puede volver al paso 1 o finalizar.

**Postcondición:** Se muestran los gastos correspondientes, sin modificar los datos registrados.

---

## CU-10 – Generar resumen de ingresos y egresos

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-18.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la fecha inicial y final del período.
2. El sistema valida las fechas.
3. El sistema consulta las ventas confirmadas y los gastos registrados del negocio dentro del período, incluyendo ambas fechas.
4. El sistema suma los importes de ventas para obtener los ingresos y los montos de gastos para obtener los egresos.
5. El sistema calcula el balance restando los egresos a los ingresos.
6. El sistema muestra el período, los ingresos, los egresos y el balance.

### Flujos alternativos

**FA1 – Paso 2 – Período inválido**

El sistema informa el error. El usuario corrige las fechas y vuelve al paso 1.

**FA2 – Paso 3 – Sin registros de ventas o gastos**

El sistema utiliza cero para el importe que no tiene registros y continúa en el paso 4.

**Postcondición:** Se genera y muestra el resumen del período sin modificar ventas ni gastos.

---

## CU-11 – Generar reporte de ventas

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-19.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario ingresa la fecha inicial y final del período.
2. El sistema valida las fechas.
3. El sistema consulta las ventas del negocio y sus detalles dentro del período, incluyendo ambas fechas.
4. El sistema calcula la cantidad de ventas y la suma de sus totales.
5. El sistema genera y muestra el reporte con el período, los identificadores, fechas, detalles, totales y cantidad de ventas.

### Flujos alternativos

**FA1 – Paso 2 – Período inválido**

El sistema solicita corregir las fechas. Se vuelve al paso 1.

**FA2 – Paso 3 – Sin ventas**

El sistema genera un reporte sin ventas, con cantidad y total iguales a cero, e informa que no hay registros en el período.

**Postcondición:** Se genera el reporte de ventas del período. No se modifican los registros de ventas.

---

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

---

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

---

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

---

## CU-15 – Consultar información de producto

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-05, RF-15.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación. Debe existir un producto registrado.

### Flujo principal

1. El usuario busca un producto por su nombre (CU-04).
2. El usuario selecciona un producto de los resultados.
3. El sistema recupera los datos actuales del producto.
4. El sistema muestra el nombre, precio, stock, categoría, stock mínimo e imagen si existe, e indica si el stock es igual o inferior al mínimo.

### Flujos alternativos

**FA1 – Paso 1 – Producto no encontrado**

El sistema informa que no hay coincidencias. El usuario puede repetir la búsqueda.

**FA2 – Paso 3 – Producto no disponible**

El sistema informa que el producto ya no existe. Se vuelve al paso 1.

**Postcondición:** Se muestran los datos actuales del producto sin modificarlos.

---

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

---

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

---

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

---

## CU-19 – Gestionar carrito

**Actor:** Empleado o responsable del negocio.

**Requerimientos relacionados:** RF-11, RF-14.

**Precondición:** El usuario debe tener la sesión iniciada y contar con permiso para realizar la operación.

### Flujo principal

1. El usuario busca el producto por su nombre y selecciona el producto que desea agregar, o selecciona un producto ya incluido en el carrito.
2. El usuario indica la cantidad que desea agregar o modificar, o solicita quitar un producto del carrito.
3. El sistema verifica que los productos que se agregan o modifican pertenezcan al negocio y que la cantidad total solicitada por producto sea un entero positivo y no supere el stock disponible. Si se solicita quitar un producto, verifica que esté incluido.
4. El sistema actualiza los productos y cantidades del carrito, calcula los subtotales y el total.
5. El sistema muestra el carrito actualizado. El usuario puede continuar desde el paso 1 o finalizar la preparación.

### Flujos alternativos

**FA1 – Paso 1 – Producto no encontrado**

El sistema informa que no hay coincidencias. Se vuelve al paso 1.

**FA2 – Paso 3 – Cantidad inválida o stock insuficiente**

El sistema informa el error sin modificar el carrito. El usuario corrige la cantidad en el paso 2.

**FA3 – Paso 3 – Producto no disponible**

El sistema informa que el producto no está disponible y solicita seleccionar otro producto. Se vuelve al paso 1.

**Postcondición:** El carrito queda actualizado temporalmente. El stock no se descuenta hasta confirmar la venta (CU-06).

---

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

---

## Decisiones pendientes de definición

- Política de registro de usuarios: quién autoriza las altas y asigna permisos a administradores y trabajadores. No se exige una sesión iniciada para el alta hasta definir esa política; el usuario no podrá asignarse privilegios por su cuenta.
- Configuración del stock mínimo: debe definirse cómo se establece su valor. La edición de ese campo en CU-02 se propone si se configura por producto; el diccionario ya incluye el atributo.
- Se propone descartar el carrito no confirmado al cerrar sesión, previa advertencia (CU-14), y mantenerlo temporalmente durante la sesión.
- Se utiliza la categoría indeterminada como ausencia de categoría (`id_categoria` nulo), conforme al diccionario de datos. En CU-01 se conserva la selección de categoría para registrar productos nuevos; la ausencia de categoría se admite al eliminarla o si se habilita su selección en la modificación.
- El botón «Actualizar base de datos» no tiene un caso de uso definitivo porque todavía no se especificó su función.
- Los reportes se muestran en pantalla; la exportación no está definida como requerimiento.
- El requisito de alerta de stock se cubre en CU-06, CU-15 y CU-20. No se trata como una acción independiente del usuario.
- Las especificaciones constituyen una actualización a partir de los requerimientos y el diccionario de datos; no son una transcripción literal de las versiones originales.
