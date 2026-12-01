# Diagrama Entidad-Relación

## Sistema de Gestión para Cotillones

El modelo representa las tablas que se utilizarán para almacenar los datos del sistema en MariaDB. Se basa en el diccionario de datos y el modelo de dominio del proyecto.

[Diagrama editable en PlantUML](Diagrama_Entidad_Relacion.puml)

## Relaciones

| Entidad | Cardinalidad | Entidad relacionada |
|---|---|---|
| provincia | 1 a 0..N | localidad |
| localidad | 1 a 0..N | negocio |
| negocio | 1 a 0..N | administradores_del_sistema |
| negocio | 1 a 0..N | trabajadores_del_negocio |
| negocio | 1 a 0..N | categorias |
| negocio | 1 a 0..N | productos |
| categorias | 0..1 a 0..N | productos |
| negocio | 1 a 0..N | ventas |
| administradores_del_sistema | 0..1 a 0..N | ventas |
| trabajadores_del_negocio | 0..1 a 0..N | ventas |
| ventas | 1 a 1..N | detalle_venta |
| productos | 1 a 0..N | detalle_venta |
| negocio | 1 a 0..N | gastos |

## Restricciones

- Cada venta debe estar asociada a un único administrador o trabajador del mismo negocio. Se completa exactamente uno de los campos `administrador_dni` y `trabajador_dni`.
- Cada venta debe tener al menos un detalle. Se controla al confirmar la transacción.
- El precio y el monto deben ser mayores que cero. El stock y el stock mínimo no pueden ser negativos. La cantidad vendida debe ser mayor que cero.
- Los nombres de categoría serán únicos dentro de cada negocio (`UNIQUE(negocio_cuit, nombre)`). Los nombres de provincia serán únicos.
- Los nombres de usuario serán únicos entre las dos tablas de usuarios; las restricciones individuales UNIQUE no garantizan por sí solas esa condición. Se debe resolver su control antes de implementar el registro y la autenticación.
- Las asociaciones entre usuarios, categorías, productos y ventas deben respetar el negocio al que pertenecen. Las FK simples no bastan para garantizarlo: se deberán validar estas condiciones en el diseño SQL definitivo y/o dentro de las transacciones de la aplicación.
- `productos.id_categoria` admite NULL. Si se elimina una categoría dejando sus productos con categoría indeterminada, se conserva `negocio_cuit`. Se propone `ON DELETE SET NULL` para esa FK. Si se elige eliminar todos sus productos, antes se comprueba que ninguno tenga ventas asociadas y se realiza todo en una única transacción.
- La FK de `detalle_venta.id_producto` debe impedir el borrado de productos vendidos (`ON DELETE RESTRICT`). Los detalles conservan el nombre, precio unitario y cantidad históricos.
- La venta y el descuento del stock se guardan en la misma transacción; si falla una operación, se revierten los cambios.
- Los totales se calculan a partir de los detalles; el carrito se mantiene temporalmente en memoria y los reportes se calculan mediante consultas. No se necesitan tablas propias para ellos.

## Consideraciones de diseño

Se mantienen las dos tablas de usuarios del modelo original. Los identificadores numéricos se proponen como claves autoincrementales. Se conserva el uso de `LONGBLOB` para las imágenes. Los campos de correo y teléfono se representan como opcionales de forma provisional, ya que todavía no se definió su obligatoriedad.

El DER contiene las diez entidades persistentes del diccionario de datos. Es una propuesta de actualización del modelo realizado en MySQL Workbench, no un archivo `.mwb` ni un script SQL ejecutable. Queda pendiente definir la política de permisos, el mecanismo de configuración del stock mínimo y las restricciones definitivas de autenticación y pertenencia al negocio.
