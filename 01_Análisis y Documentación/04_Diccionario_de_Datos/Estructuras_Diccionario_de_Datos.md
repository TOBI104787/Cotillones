# Estructuras del diccionario de datos

## Sistema de Gestión para Cotillones

Las estructuras de datos representan los elementos que componen los almacenamientos y los flujos de datos del sistema.

## 1. Notación

| Símbolo | Significado |
| - | - |
| = | Definición de una estructura de datos. |
| + | Secuencia de componentes. |
| \[a \\| b\] | Selección de una sola alternativa. |
| 0\{elemento\}N | Repetición de cero o más elementos. |
| 1\{elemento\}N | Repetición de uno o más elementos. |
| (elemento) | Componente opcional. |
| @ | Identificador único de un almacenamiento (clave primaria). |


N indica que no se ha establecido una cantidad máxima de elementos.

## 2. Estructuras de almacenamiento

Corresponden a las entidades que se almacenarán en MariaDB. Los tipos, longitudes y dominios de los atributos se encuentran definidos en el diccionario de datos.

### Provincia

```
Provincia = @id_provincia + nombre
```

### Localidad

```
Localidad = @id_localidad + nombre + id_provincia
```

### Negocio

```
Negocio = @cuit + nombre + direccion + clave_de_acceso_hash + id_localidad
```

### AdministradorSistema

```
AdministradorSistema = @dni + nombre + apellido + (correo_electronico)
                     + (telefono) + nombre_de_usuario + contrasena_hash
                     + negocio_cuit
```

### TrabajadorNegocio

```
TrabajadorNegocio = @dni + nombre + apellido + (correo_electronico)
                  + (telefono) + nombre_de_usuario + contrasena_hash
                  + negocio_cuit
```

### Categoria

```
Categoria = @id_categoria + nombre + (imagen) + negocio_cuit
```

### Producto

```
Producto = @id_producto + nombre + precio + stock + stock_minimo
         + (imagen) + (id_categoria) + negocio_cuit
```

### Venta

```
Venta = @id_venta + fecha + total + negocio_cuit
      + [administrador_dni | trabajador_dni]
```

### DetalleVenta

```
DetalleVenta = @id_detalle + id_venta + id_producto + nombre_producto
             + cantidad + precio_unitario + subtotal
```

### Gasto

```
Gasto = @id_gasto + descripcion + fecha + monto + negocio_cuit
```

## 3. Estructuras temporales y calculadas

Estas estructuras no requieren tablas propias en MariaDB.

### VentaCompleta

```
VentaCompleta = Venta + 1{DetalleVenta}N
```

### ItemCarrito

```
ItemCarrito = id_producto + nombre_producto + cantidad + precio_unitario
            + subtotal
```

### Carrito

```
Carrito = negocio_cuit + 0{ItemCarrito}N + total
```

### ResumenIngresosEgresos

```
ResumenIngresosEgresos = negocio_cuit + fecha_desde + fecha_hasta
                       + ingresos + egresos + balance
```

### ReporteVentas

```
ReporteVentas = negocio_cuit + fecha_desde + fecha_hasta
              + 0{VentaCompleta}N + cantidad_ventas + total_ventas
```

## 4. Estructuras de flujos de datos

Las siguientes estructuras se utilizan para intercambiar datos durante los casos de uso. No representan tablas adicionales. Los datos de negocio y del usuario se obtienen de la sesión cuando corresponde.

### Usuarios y sesión

```
DatosInicioSesion = nombre_de_usuario + contrasena
DatosRegistroUsuario = dni + nombre + apellido + (correo_electronico)
                     + (telefono) + nombre_de_usuario + contrasena
                     + negocio_cuit
Confirmacion = [confirmar | cancelar]
```

La contraseña ingresada se utiliza temporalmente para autenticar al usuario o generar su hash. No se almacena como texto plano ni se incluye en los resultados mostrados.

### Productos

```
DatosRegistroProducto = nombre + precio + stock + id_categoria + (imagen)
BusquedaProducto = nombre
SeleccionProducto = id_producto
ListadoProductos = 0{Producto}N

DatoAModificarProducto = [nombre | precio | stock | id_categoria
                         | imagen | stock_minimo]
DatosModificacionProducto = id_producto + 1{DatoAModificarProducto}6
SolicitudEliminarProducto = id_producto + Confirmacion
DatosStock = id_producto + stock + stock_minimo + (AlertaStock)
AlertaStock = mensaje_alerta
```

Cada dato seleccionado lleva su nuevo valor. Un campo no puede repetirse dentro de una misma modificación. La edición de stock\_minimo depende de la configuración pendiente. Para registrar un producto se utiliza el mínimo establecido y se selecciona una categoría existente.

### Categorías

```
DatosRegistroCategoria = nombre + (imagen)
BusquedaCategoria = nombre
SeleccionCategoria = id_categoria
ListadoCategorias = 0{Categoria}N
DatoAModificarCategoria = [nombre | imagen]
DatosModificacionCategoria = id_categoria + 1{DatoAModificarCategoria}2
OpcionEliminarCategoria = [dejar_categoria_indeterminada | eliminar_productos]
SolicitudEliminarCategoria = id_categoria + (OpcionEliminarCategoria)
                           + Confirmacion
```

La opción de eliminación se solicita si la categoría tiene productos asociados. Si se elige eliminar los productos, ninguno puede estar asociado a una venta.

### Carrito y ventas

```
DatosCantidadCarrito = id_producto + cantidad
OperacionCarrito = [AgregarProductoCarrito | ModificarCantidadCarrito
                    | QuitarProductoCarrito]
AgregarProductoCarrito = DatosCantidadCarrito
ModificarCantidadCarrito = DatosCantidadCarrito
QuitarProductoCarrito = id_producto
DatosRegistroVenta = 1{ItemCarrito}N + Confirmacion
ResultadoVenta = VentaCompleta + 0{AlertaProducto}N
AlertaProducto = id_producto + stock + stock_minimo + AlertaStock
```

El carrito no descuenta stock. El sistema vuelve a verificar las cantidades cuando se confirma la venta y guarda los detalles y el stock actualizado en una misma transacción.

### Gastos y consultas por período

```
DatosRegistroGasto = descripcion + fecha + monto
Periodo = fecha_desde + fecha_hasta
ConsultaPorFecha = [fecha_consulta | Periodo]
ListadoVentas = 0{VentaCompleta}N
ListadoGastos = 0{Gasto}N
```

### Respuestas del sistema

```
ResultadoOperacion = [MensajeConfirmacion | MensajeError]
MensajeConfirmacion = mensaje_confirmacion
MensajeError = mensaje_error
```

Los mensajes son cadenas de texto de longitud no establecida. fecha\_consulta es una fecha válida. Las alternativas de confirmación y eliminación representan valores discretos utilizados durante los flujos, no nuevos atributos de almacenamiento.

## 5. Correspondencia con los casos de uso

| Caso de uso | Estructura principal de entrada | Estructura de salida exitosa |
| - | - | - |
| CU-01 – Registrar producto | DatosRegistroProducto + Confirmacion | Producto |
| CU-02 – Modificar producto | BusquedaProducto + DatosModificacionProducto + Confirmacion | Producto |
| CU-03 – Eliminar producto | BusquedaProducto + SolicitudEliminarProducto | MensajeConfirmacion |
| CU-04 – Buscar producto | BusquedaProducto | ListadoProductos |
| CU-05 – Registrar categoría | DatosRegistroCategoria + Confirmacion | Categoria |
| CU-06 – Registrar venta | DatosRegistroVenta | ResultadoVenta |
| CU-07 – Consultar ventas | ConsultaPorFecha | ListadoVentas |
| CU-08 – Registrar gasto | DatosRegistroGasto + Confirmacion | Gasto |
| CU-09 – Consultar gastos | ConsultaPorFecha | ListadoGastos |
| CU-10 – Generar resumen de ingresos y egresos | Periodo | ResumenIngresosEgresos |
| CU-11 – Generar reporte de ventas | Periodo | ReporteVentas |
| CU-12 – Iniciar sesión | DatosInicioSesion | Confirmación de inicio de sesión y acceso a las funciones autorizadas. |
| CU-13 – Registrar usuario | DatosRegistroUsuario + Confirmacion | MensajeConfirmacion |
| CU-14 – Cerrar sesión | Confirmacion | Confirmación de cierre de sesión. |
| CU-15 – Consultar información de producto | SeleccionProducto | Producto + (AlertaStock) |
| CU-16 – Buscar categoría | BusquedaCategoria | ListadoCategorias |
| CU-17 – Modificar categoría | BusquedaCategoria + DatosModificacionCategoria + Confirmacion | Categoria |
| CU-18 – Eliminar categoría | BusquedaCategoria + SolicitudEliminarCategoria | MensajeConfirmacion |
| CU-19 – Gestionar carrito | OperacionCarrito | Carrito |
| CU-20 – Consultar stock | SeleccionProducto | DatosStock |


En las operaciones que no se completan correctamente, se muestra un mensaje de error. En los listados sin coincidencias, se muestra un aviso al usuario. Los datos de salida no incluyen hashes ni contraseñas.

## 6. Restricciones

- Cada identificador marcado con @ debe ser único y no nulo.

- Un producto puede quedar con categoría indeterminada (id\_categoria nulo).

- Una venta debe contener uno o más detalles y asociarse exactamente a un administrador o a un trabajador.

- Un carrito puede estar vacío antes de registrar una venta.

- El precio y la cantidad de cada detalle de venta deben ser mayores que cero.

- subtotal = cantidad × precio\_unitario.

- El total de una venta o carrito es la suma de sus subtotales.

- El stock no puede ser negativo; la alerta se muestra cuando es igual o inferior al stock mínimo.

- balance = ingresos - egresos.

- La fecha final de un período debe ser igual o posterior a la inicial. Se incluyen ambas fechas en la consulta.

**Nota:** se mantienen los atributos del diccionario de datos y del DER. El correo electrónico y el teléfono se representan como opcionales siguiendo la propuesta del DER; su obligatoriedad aún debe confirmarse. Las estructuras de flujo son definiciones derivadas de los casos de uso, no nuevos requerimientos ni tablas. La función «Actualizar base de datos» queda pendiente de definición.

