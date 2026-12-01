# **Reglas de negocio:**

## **Hechos:**

1. Cada usuario está asociado a un negocio.

2. Existen dos tipos de usuarios: administradores del sistema y trabajadores del negocio.

3. Cada producto pertenece a un negocio y puede tener una categoría asignada.

4. Cada categoría pertenece a un negocio.

5. Toda venta tiene una fecha de venta registrada y contiene uno o más productos.

6. Toda compra tiene una fecha de compra registrada.

7. Cada pago de una venta se realiza mediante un método de pago.

8. Cada detalle de venta registra el producto, la cantidad y el precio unitario al momento de la venta.

9. Todo gasto tiene una descripción, una fecha y un monto registrado.

10. Se lleva un registro de la cantidad en stock y del stock mínimo de cada producto.

## **Restricciones:**

1. No se venden productos sin stock ni cantidades superiores al stock disponible.

2. Se debe dar de baja un producto cuando deja de existir a nivel comercial.

3. No se registran productos sin nombre, precio, stock inicial o categoría.

4. El precio de un producto debe ser mayor a cero.

5. El stock y el stock mínimo no pueden ser negativos.

6. No se registran ventas sin productos o con cantidades menores o iguales a cero.

7. No se eliminan productos asociados a ventas realizadas. Si deben darse de baja, se conserva su registro histórico.

8. Al eliminar una categoría con productos asociados, se podrá dejar los productos con categoría indeterminada o eliminarlos, siempre que ninguno de los productos que se vayan a eliminar esté asociado a ventas.

9. Al modificar un producto, solo se modifican los datos seleccionados, sin alterar los datos históricos de las ventas.

10. El monto de un gasto debe ser mayor a cero.

11. La fecha inicial de una consulta o reporte no puede ser posterior a la fecha final.

12. Solo los usuarios con la sesión iniciada y los permisos correspondientes pueden realizar las operaciones protegidas del negocio.

13. El usuario debe confirmar el registro o la modificación de un producto antes de guardar los datos.

## **Acciones disparadoras:**

1. Si el stock de un producto alcanza o es inferior al stock mínimo establecido, se dará una alerta la próxima vez que se abra el sistema.

2. Al confirmar y registrar una venta, se descontarán del stock las cantidades vendidas de cada producto.

3. Al eliminar una categoría y elegir conservar sus productos, estos quedarán con categoría indeterminada.

## **Cálculos:**

1. El subtotal de cada detalle de venta se calcula multiplicando el precio unitario del producto por la cantidad vendida.

2. El precio total de la venta se calcula sumando los subtotales de los productos vendidos.

3. El total de ingresos diarios se calcula sumando todas las ventas realizadas en el día.

4. El total de ingresos de un período se calcula sumando los importes de todas las ventas realizadas durante ese período.

5. El total de egresos de un período se calcula sumando los montos de todos los gastos registrados durante ese período.

6. El resumen financiero se calcula restando los egresos a los ingresos del período.

7. El stock restante de un producto después de una venta se calcula restando la cantidad vendida al stock disponible antes de la venta.

## **Inferencias:**

1. Si los gastos superan los ingresos, el negocio es deficitario en el período consultado.

2. Si los ingresos superan los egresos, el negocio presenta un balance positivo en el período consultado.

3. Si los ingresos son iguales a los egresos, el balance del período es cero.

4. Si el stock de un producto es igual a cero, el producto no está disponible para la venta.

5. Si el stock de un producto es menor o igual al stock mínimo establecido, el producto requiere reposición de stock.

