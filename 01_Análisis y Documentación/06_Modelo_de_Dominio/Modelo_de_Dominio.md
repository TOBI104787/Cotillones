# Modelo de dominio

## Sistema de Gestión para Cotillones

El modelo de dominio representa los conceptos que intervienen en el funcionamiento del negocio, sus atributos y las relaciones entre ellos. Se basa en los requerimientos funcionales, el diccionario de datos y las especificaciones de los casos de uso.

**Diagrama:** [Modelo de dominio en PlantUML](Modelo_de_Dominio.puml).

## Relaciones principales

| Entidades | Multiplicidad | Descripción |
|---|---|---|
| Provincia – Localidad | 1 a 0..* | Cada localidad pertenece a una provincia. |
| Localidad – Negocio | 1 a 0..* | Cada negocio se encuentra en una localidad. |
| Negocio – Usuario | 1 a 0..* | Cada usuario pertenece a un negocio. |
| Negocio – Categoria | 1 a 0..* | Cada categoría pertenece a un negocio. |
| Negocio – Producto | 1 a 0..* | Cada producto pertenece a un negocio. |
| Categoria – Producto | 0..1 a 0..* | Un producto puede tener una categoría o quedar sin categoría asignada. |
| Negocio – Venta | 1 a 0..* | Cada venta corresponde a un negocio. |
| Usuario – Venta | 1 a 0..* | Cada venta es registrada por un único usuario. |
| Venta – DetalleVenta | 1 a 1..* | Cada venta contiene uno o más detalles. |
| Producto – DetalleVenta | 1 a 0..* | Cada detalle corresponde a un producto. |
| Negocio – Gasto | 1 a 0..* | Cada gasto corresponde a un negocio. |
| Negocio – Carrito | 1 a 0..* | Cada carrito corresponde a un negocio. |
| Carrito – ItemCarrito | 1 a 0..* | El carrito puede estar vacío o contener varios productos. |
| Producto – ItemCarrito | 1 a 0..* | Cada ítem corresponde a un producto. |
| Negocio – ResumenIngresosEgresos | 1 a 0..* | Cada resumen corresponde a un negocio y un período. |
| Negocio – ReporteVentas | 1 a 0..* | Cada reporte corresponde a un negocio y un período. |

Usuario se generaliza en AdministradorSistema y TrabajadorNegocio. Se utiliza esta clase común para representar los datos compartidos y asociar cada venta a un único usuario, independientemente de su tipo. Esta generalización conceptual no modifica por sí sola las dos tablas del modelo relacional.

## Reglas principales

- El precio debe ser mayor que cero y el stock no puede ser negativo.
- Si se elimina una categoría, sus productos podrán quedar sin categoría o eliminarse todos, según la opción confirmada. No se podrán eliminar productos asociados a ventas.
- Los usuarios, productos, categorías, ventas y gastos relacionados deben pertenecer al mismo negocio.
- El carrito no descuenta stock; al confirmar una venta se verifica nuevamente el stock, se registran los detalles y se descuentan las cantidades vendidas.
- Los detalles de venta conservan el nombre, la cantidad y el precio unitario del producto al momento de la venta.
- El total de una venta es la suma de los subtotales de sus detalles.
- Se genera una alerta cuando el stock es igual o inferior al stock mínimo.
- Los ingresos y egresos se calculan a partir de las ventas y gastos del período. El balance es la diferencia entre ambos.

## Aclaraciones

- Los atributos precedidos por `/` son calculados. Esto no impide que los importes de una venta se almacenen para conservar su historial, como se establece en el diccionario de datos.
- Las asociaciones representan las relaciones entre los conceptos, por lo que no se repiten las claves foráneas como atributos.
- Carrito e ItemCarrito son conceptos temporales. ResumenIngresosEgresos y ReporteVentas son resultados calculados; no necesitan tablas propias en el alcance actual.
- No se incluyen pantallas, controladores, repositorios ni métodos, ya que corresponden al diseño del software y no al modelo de dominio.
- El stock mínimo y la política de permisos todavía requieren una definición concreta. Se representa la estructura necesaria sin imponer valores ni permisos no establecidos.
