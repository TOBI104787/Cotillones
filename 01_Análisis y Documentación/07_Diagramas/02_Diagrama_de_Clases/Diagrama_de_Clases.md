# Diagrama de clases

## Sistema de Gestión para Cotillones

El diagrama representa el diseño de la aplicación de escritorio que se desarrollará en Python mediante Programación Orientada a Objetos y MariaDB. Se basa en el modelo de dominio, el diccionario de datos, el DER y los veinte casos de uso actualizados.

## Organización de las clases

| Grupo | Responsabilidad |
| - | - |
| Presentación (boundary) | Recibir los datos ingresados por el usuario, mostrar resultados y solicitar confirmaciones. |
| Aplicación (control) | Coordinar los casos de uso, validar permisos y ejecutar las operaciones. |
| Dominio (entity) | Representar los datos y comportamientos propios del negocio. |
| Persistencia (repository) | Consultar y almacenar datos en MariaDB. |


## Relaciones principales

- AdministradorSistema y TrabajadorNegocio heredan de Usuario.

- Una categoría puede tener varios productos; un producto puede no tener categoría.

- Una venta contiene uno o más detalles de venta (composición).

- Un carrito contiene cero o más ítems (composición).

- Los controladores utilizan los repositorios para consultar y guardar datos.

## Correspondencia con los casos de uso

| Casos de uso | Controlador |
| - | - |
| CU-01 a CU-04, CU-15 y CU-20 | ControladorProducto |
| CU-05, CU-16 a CU-18 | ControladorCategoria |
| CU-06 y CU-07 | ControladorVenta |
| CU-08 y CU-09 | ControladorGasto |
| CU-10 y CU-11 | ControladorReporte |
| CU-12 a CU-14 | ControladorAutenticacion |
| CU-19 | ControladorCarrito |


## Criterios de implementación

- Los atributos privados se indican con - y los métodos públicos con +. En Python se utilizará la convención de atributos internos y propiedades cuando corresponda.

- Decimal se utilizará para los importes monetarios; date y datetime para fechas y horas.

- Los identificadores de entidades nuevas pueden ser None hasta que MariaDB los asigne; al guardar, el repositorio devuelve el identificador y el controlador lo incorpora al objeto.

- Las asociaciones con objetos del dominio representan las claves foráneas del DER. Los repositorios reconstruyen los objetos a partir de los registros. Venta.usuario corresponde a exactamente uno de los dos DNI del DER.

- Las pantallas solicitan confirmación antes de invocar los métodos que guardan cambios. Los controladores vuelven a validar datos y permisos antes de ejecutar la operación. Una cancelación no guarda datos.

- En CU-01 se validan los campos obligatorios y el precio; en CU-02 se busca por nombre y se modifican solo los datos elegidos, sin cambiar el identificador. Las validaciones que fallan deben informar el error sin guardar cambios.

- Los controladores obtienen el negocio y los permisos de la sesión, nunca de un valor libre ingresado en una pantalla. El registro de usuarios tiene su propia política de autorización. Los nombres de usuario deben ser únicos entre las dos tablas; se debe garantizar el control de unicidad de forma atómica antes de guardar.

- Al eliminar productos se verifica que no estén asociados a ventas. Al eliminar una categoría se puede dejar sus productos sin categoría o eliminar todos, siempre que ninguno tenga ventas. La validación y los cambios se realizan dentro de una transacción; las claves foráneas deben proteger el historial.

- El carrito agrupa cantidades por producto. Agregar o modificar cantidades no cambia el stock. Al preparar la venta se validan los productos, se calculan los importes y se muestra el detalle para confirmar. El controlador registra la venta confirmada con sus detalles y fecha, revalida el stock agregado bajo bloqueo transaccional y actualiza el stock. Si falla, revierte toda la operación y conserva el carrito. Si los datos del detalle que se mostraron para confirmar deben cambiar, se requiere una nueva confirmación. Solo después de guardar correctamente se vacía el carrito y se muestran las alertas de stock mínimo.

- Los detalles de venta conservan el nombre, precio unitario y cantidad originales. El total y subtotal se calculan a partir de los detalles y se guardan en las columnas del DER; no se exponen métodos para modificar ventas confirmadas.

- Los reportes son calculados a partir de ventas y gastos del negocio. Los períodos incluyen ambos extremos. El carrito y los reportes no requieren tablas propias.

- Seguridad encapsula el cálculo y la comprobación de hashes de contraseñas. El algoritmo seguro concreto y el conector de MariaDB se definirán en la implementación; Connection representa el tipo de conexión del conector elegido.

## Decisiones pendientes

- Definir quién puede registrar usuarios y qué permisos tiene cada tipo de usuario.

- Definir cómo se configura el stock mínimo.

- Confirmar la política de descarte del carrito al cerrar sesión, con advertencia al usuario.

- Definir el funcionamiento de la opción «Actualizar base de datos».

Las clases de presentación, controladores, sesión, seguridad y repositorios son propuestas de diseño para la implementación. No agregan nuevas funcionalidades ni nuevas tablas al DER. Los métodos son firmas previstas, no código Python ejecutable. No se define todavía una biblioteca gráfica específica.
