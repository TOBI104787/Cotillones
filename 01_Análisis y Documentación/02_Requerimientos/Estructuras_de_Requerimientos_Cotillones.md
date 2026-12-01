# Estructuras de requerimientos

## Sistema de Gestión para Cotillones

## Requerimientos funcionales

Se detallan los datos de entrada, el procesamiento y los datos de salida de cada requerimiento funcional, respetando la numeración de los requerimientos y de los casos de uso.

**Actor:** Empleado o responsable del negocio.

**Condiciones generales:** El usuario debe tener la sesión iniciada y los permisos correspondientes para las operaciones protegidas. Las operaciones se limitan al negocio asociado al usuario. El inicio de sesión y el registro de usuarios tienen sus propias precondiciones. Si una operación requiere confirmación, no se guardan los cambios hasta que el usuario confirme.

### RF-01 – Registrar usuarios

| Elemento | Descripción |
| - | - |
| Entrada | DNI, nombre, apellido, correo electrónico, teléfono, nombre de usuario, contraseña y CUIT del negocio. |
| Procesamiento | Validar los datos, comprobar que el negocio exista y que el nombre de usuario no esté repetido, verificar la autorización del alta y solicitar confirmación. Guardar los datos con el tipo de usuario autorizado y el hash de la contraseña. |
| Salida | Usuario registrado o mensaje de error. |
| Caso de uso | CU-13 – Registrar usuario. |


### RF-02 – Iniciar y cerrar sesión

| Elemento | Descripción |
| - | - |
| Entrada | Nombre de usuario y contraseña para iniciar sesión; solicitud y confirmación para cerrar sesión. |
| Procesamiento | Al iniciar, verificar las credenciales e identificar el negocio y los permisos. Al cerrar, finalizar la sesión y descartar el carrito pendiente previa advertencia, si corresponde. |
| Salida | Sesión iniciada con las funciones autorizadas, sesión cerrada o mensaje de error. |
| Casos de uso | CU-12 – Iniciar sesión; CU-14 – Cerrar sesión. |


### RF-03 – Registrar productos

| Elemento | Descripción |
| - | - |
| Entrada | Nombre, precio, stock, categoría e imagen opcional. Se utiliza el stock mínimo establecido. |
| Procesamiento | Validar los datos obligatorios, el precio positivo, el stock no negativo y la categoría existente del negocio. Si faltan datos o el precio no es válido, solicitar su corrección. Mostrar los datos y pedir confirmación antes de registrar el producto. |
| Salida | Producto registrado con su identificador o mensaje de error. |
| Caso de uso | CU-01 – Registrar producto. |


### RF-04 – Buscar productos por nombre

| Elemento | Descripción |
| - | - |
| Entrada | Nombre o parte del nombre del producto. |
| Procesamiento | Buscar coincidencias entre los productos del negocio. |
| Salida | Listado de productos encontrados o aviso de que no existen coincidencias. |
| Caso de uso | CU-04 – Buscar producto. |


### RF-05 – Consultar información de productos

| Elemento | Descripción |
| - | - |
| Entrada | Producto seleccionado de los resultados de búsqueda (id\_producto). |
| Procesamiento | Recuperar los datos del producto seleccionado y comprobar su stock mínimo. |
| Salida | Nombre, precio, stock, stock mínimo, categoría (o categoría indeterminada), imagen si existe y alerta de stock bajo cuando corresponda. |
| Caso de uso | CU-15 – Consultar información de producto. |


### RF-06 – Modificar los datos de productos existentes

| Elemento | Descripción |
| - | - |
| Entrada | Nombre para buscar el producto, identificador del producto seleccionado y nuevos valores de los campos a modificar: nombre, precio, stock, categoría, imagen o stock mínimo si su edición está habilitada. |
| Procesamiento | Buscar por nombre, mostrar los datos actuales, validar los nuevos valores, pedir confirmación y modificar únicamente los datos seleccionados. Conservar el identificador y los datos históricos de las ventas. |
| Salida | Producto con los datos seleccionados modificados o mensaje de error. |
| Caso de uso | CU-02 – Modificar producto. |


### RF-07 – Eliminar productos

| Elemento | Descripción |
| - | - |
| Entrada | Nombre para buscar el producto, identificador del producto seleccionado y confirmación. |
| Procesamiento | Verificar que el producto no esté asociado a ventas. Si no tiene ventas asociadas y el usuario confirma, eliminarlo. |
| Salida | Confirmación de eliminación o aviso de que no se puede eliminar el producto. |
| Caso de uso | CU-03 – Eliminar producto. |


### RF-08 – Registrar categorías

| Elemento | Descripción |
| - | - |
| Entrada | Nombre de la categoría e imagen opcional. |
| Procesamiento | Validar los datos y comprobar que no exista otra categoría con el mismo nombre en el negocio. Solicitar confirmación y registrar la categoría. |
| Salida | Categoría registrada con su identificador o mensaje de error. |
| Caso de uso | CU-05 – Registrar categoría. |


### RF-09 – Buscar categorías por nombre

| Elemento | Descripción |
| - | - |
| Entrada | Nombre o parte del nombre de la categoría. |
| Procesamiento | Buscar las categorías del negocio que coincidan con el nombre ingresado. |
| Salida | Listado de categorías encontradas o aviso de que no existen coincidencias. |
| Caso de uso | CU-16 – Buscar categoría. |


### RF-10 – Modificar y eliminar categorías

| Elemento | Descripción |
| - | - |
| Entrada | Nombre para buscar la categoría, identificador seleccionado, datos a modificar (nombre o imagen) o solicitud de eliminación. Si tiene productos asociados, opción de dejarlos con categoría indeterminada o eliminarlos todos. |
| Procesamiento | Al modificar, validar los datos y guardar únicamente los cambios confirmados. Al eliminar, verificar los productos asociados y aplicar la opción confirmada en una transacción. Si algún producto está asociado a ventas, no se permite eliminar todos los productos. |
| Salida | Categoría modificada o eliminada; productos sin categoría asignada o eliminados según la opción confirmada, o mensaje de error. |
| Casos de uso | CU-17 – Modificar categoría; CU-18 – Eliminar categoría. |


### RF-11 – Agregar productos al carrito y modificar cantidades

| Elemento | Descripción |
| - | - |
| Entrada | Producto seleccionado, operación (agregar, modificar cantidad o quitar) y cantidad cuando corresponda. |
| Procesamiento | Comprobar que el producto exista y que la cantidad total solicitada no supere el stock disponible. Actualizar el carrito y calcular subtotales y total. No descontar stock. |
| Salida | Carrito actualizado con productos, cantidades, precios, subtotales y total, o mensaje de error. |
| Caso de uso | CU-19 – Gestionar carrito. |


### RF-12 – Registrar ventas

| Elemento | Descripción |
| - | - |
| Entrada | Carrito con al menos un producto, usuario de la sesión y confirmación de la venta. |
| Procesamiento | Verificar productos y cantidades, calcular subtotales y total, mostrar el detalle y pedir confirmación. Revalidar el stock al confirmar y registrar la venta, sus detalles y el descuento de stock en una misma transacción. |
| Salida | Venta registrada con identificador, fecha, usuario, detalles y total; carrito vacío y alertas de stock cuando corresponda. Si falla, no se guarda la venta ni se descuenta stock y se conserva el carrito. |
| Caso de uso | CU-06 – Registrar venta. |


### RF-13 – Consultar ventas por fecha o período

| Elemento | Descripción |
| - | - |
| Entrada | Fecha de consulta o fechas inicial y final. |
| Procesamiento | Validar el período y consultar las ventas del negocio, incluyendo ambas fechas. |
| Salida | Listado de ventas con identificador, fecha y total, con acceso a sus detalles; aviso si no hay registros. |
| Caso de uso | CU-07 – Consultar ventas. |


### RF-14 – Actualizar el stock al registrar una venta

| Elemento | Descripción |
| - | - |
| Entrada | Productos y cantidades de la venta confirmada; stock actual de cada producto. |
| Procesamiento | Verificar nuevamente el stock y restar las cantidades vendidas de cada producto dentro de la misma transacción que registra la venta. |
| Salida | Stock actualizado, o reversión de la operación completa si ocurre un error. |
| Caso de uso | CU-06 – Registrar venta. |


### RF-15 – Consultar stock y alertar por stock mínimo

| Elemento | Descripción |
| - | - |
| Entrada | Producto seleccionado o productos afectados por una venta. |
| Procesamiento | Recuperar o verificar el stock actualizado y compararlo con el stock mínimo establecido. |
| Salida | Stock disponible y alerta cuando sea igual o inferior al mínimo. |
| Casos de uso | CU-20 – Consultar stock; CU-15 – Consultar información de producto; CU-06 – Registrar venta. |


### RF-16 – Registrar gastos del negocio

| Elemento | Descripción |
| - | - |
| Entrada | Descripción, fecha y monto del gasto. |
| Procesamiento | Validar que los datos estén completos, que la fecha sea válida y que el monto sea mayor que cero. Solicitar confirmación y registrar el gasto. |
| Salida | Gasto registrado con su identificador o mensaje de error. |
| Caso de uso | CU-08 – Registrar gasto. |


### RF-17 – Consultar gastos por fecha o período

| Elemento | Descripción |
| - | - |
| Entrada | Fecha de consulta o fechas inicial y final. |
| Procesamiento | Validar el período y consultar los gastos del negocio, incluyendo ambas fechas. |
| Salida | Listado de gastos con descripción, fecha y monto, o aviso si no hay registros. |
| Caso de uso | CU-09 – Consultar gastos. |


### RF-18 – Generar resumen de ingresos y egresos

| Elemento | Descripción |
| - | - |
| Entrada | Fecha inicial y fecha final del período. |
| Procesamiento | Validar las fechas, sumar los totales de ventas y los montos de gastos del negocio dentro del período y calcular el balance como ingresos menos egresos. Si no hay registros de algún tipo, utilizar cero para su suma. |
| Salida | Período, ingresos, egresos y balance. |
| Caso de uso | CU-10 – Generar resumen de ingresos y egresos. |


### RF-19 – Generar reportes de ventas

| Elemento | Descripción |
| - | - |
| Entrada | Fecha inicial y fecha final del período. |
| Procesamiento | Validar las fechas, consultar ventas y detalles, contar las ventas y sumar sus totales. |
| Salida | Reporte con período, ventas, detalles, cantidad de ventas e importe total; si no hay ventas, cantidad y total iguales a cero. |
| Caso de uso | CU-11 – Generar reporte de ventas. |


### RF-20 – Validar datos y solicitar confirmación de productos

| Elemento | Descripción |
| - | - |
| Entrada | Datos de un producto nuevo o cambios seleccionados de uno existente; respuesta del usuario a la confirmación. |
| Procesamiento | Verificar que los datos requeridos estén completos y que los valores sean válidos. Informar los errores para que el usuario corrija los datos. Mostrar los datos válidos y solicitar confirmación. |
| Salida | Datos validados y confirmados para su registro o modificación, o aviso de error o cancelación sin guardar cambios. |
| Casos de uso | CU-01 – Registrar producto (FA1: faltan datos; FA2: precio inválido); CU-02 – Modificar producto. |


## Requerimientos no funcionales

| Código | Requerimiento | Forma de comprobación |
| - | - | - |
| RNF-01 | Interfaz gráfica sencilla e intuitiva. | Realizar las operaciones habituales y comprobar que los formularios, opciones y mensajes sean comprensibles. |
| RNF-02 | Diseño visual uniforme, con fondo oscuro y elementos coloridos. | Revisar que las pantallas conserven los estilos definidos en Pencil y sean legibles. |
| RNF-03 | Respuesta en menos de un segundo para búsquedas y consultas simples en condiciones normales de uso. | Medir los tiempos desde que se solicita la operación hasta que se muestran los resultados, con datos representativos del negocio. |
| RNF-04 | Compatibilidad con Windows, macOS y GNU/Linux en equipos de escritorio y notebooks. | Instalar y ejecutar la aplicación en los tres sistemas y verificar las funciones principales. |
| RNF-05 | Persistencia de datos en MariaDB. | Registrar datos, cerrar la aplicación, volver a iniciarla y comprobar que se conservan. |
| RNF-06 | Autenticación y permisos de usuario. | Comprobar que sin sesión o sin autorización no se pueden realizar las operaciones protegidas. |
| RNF-07 | Almacenamiento seguro de contraseñas sin texto plano. | Revisar que la base de datos almacene hashes seguros y que la autenticación valide las contraseñas sin recuperar el texto original. |
| RNF-08 | Integridad y consistencia de los datos. | Comprobar relaciones válidas, stock no negativo y conservación del historial de ventas al modificar o eliminar datos. |
| RNF-09 | Manejo de errores sin operaciones parcialmente guardadas. | Simular un fallo durante el registro de una venta o la eliminación de una categoría y verificar que se revierten los cambios de la transacción fallida. |
| RNF-10 | Desarrollo en Python utilizando POO. | Revisar las clases, sus métodos, sus responsabilidades y su correspondencia con el diagrama de clases. |
| RNF-11 | Código organizado y documentado. | Revisar la separación de responsabilidades, los nombres de clases y métodos y la documentación del repositorio. |


## Consideraciones pendientes

- Definir la autorización del registro de usuarios y los permisos de administradores y trabajadores.

- Definir el valor y la forma de configuración del stock mínimo.

- Confirmar el descarte del carrito al cerrar sesión, tal como se propone en CU-14.

- Confirmar las condiciones de prueba del rendimiento (equipo y volumen de datos).

- Definir la función del botón «Actualizar base de datos». No se incorpora como requerimiento adicional hasta contar con su definición.

Las estructuras se basan en los requerimientos corregidos, el diccionario de datos y las especificaciones de los casos de uso CU-01 a CU-20. Los identificadores de registros y el CUIT del negocio se obtienen de la selección y de la sesión cuando corresponde; no se requiere que el usuario los escriba manualmente en cada operación. Las salidas de reportes son datos calculados para mostrar en pantalla, sin asumir una función de exportación.

