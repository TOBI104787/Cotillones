# Diccionario de datos

## Sistema de Gestión para Cotillones

El diccionario de datos describe las entidades del sistema, sus atributos, tipos de datos, longitudes, dominios de valores y relaciones. El modelo se utilizará como referencia para el diseño de la base de datos MariaDB y la programación en Python.

## 1. Entidades de almacenamiento

**Referencias:** PK = clave primaria; FK = clave foránea. El guion (–) indica que no se establece una longitud de caracteres. En los decimales, la longitud indica la precisión total y la cantidad de cifras decimales.

### Provincia (`provincia`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_provincia | Entero | – | PK. Identificador único, mayor que cero. |
| nombre | Cadena | 45 | Nombre de la provincia, obligatorio y único. |

### Localidad (`localidad`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_localidad | Entero | – | PK. Identificador único, mayor que cero. |
| nombre | Cadena | 45 | Nombre de la localidad, obligatorio. |
| id_provincia | Entero | – | FK. Provincia a la que pertenece la localidad. |

### Negocio (`negocio`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| cuit | Cadena | 11 | PK. CUIT del negocio, compuesto por 11 dígitos sin guiones. |
| nombre | Cadena | 45 | Nombre del negocio, obligatorio. |
| direccion | Cadena | 100 | Dirección del negocio, obligatoria. |
| clave_de_acceso_hash | Cadena | 255 | Hash de la clave de acceso del negocio. No contiene la clave original. |
| id_localidad | Entero | – | FK. Localidad donde se encuentra el negocio. |

### AdministradorSistema (`administradores_del_sistema`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| dni | Cadena | 8 | PK. Documento del administrador, de 7 u 8 dígitos para DNI argentino. |
| nombre | Cadena | 45 | Nombre del administrador, obligatorio. |
| apellido | Cadena | 45 | Apellido del administrador, obligatorio. |
| correo_electronico | Cadena | 254 | Correo electrónico con formato válido. |
| telefono | Cadena | 20 | Número de teléfono. Admite prefijo internacional. |
| nombre_de_usuario | Cadena | 45 | Nombre de usuario para iniciar sesión, único. |
| contrasena_hash | Cadena | 255 | Hash seguro de la contraseña. No contiene la contraseña original. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio asociado. |

### TrabajadorNegocio (`trabajadores_del_negocio`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| dni | Cadena | 8 | PK. Documento del trabajador, de 7 u 8 dígitos para DNI argentino. |
| nombre | Cadena | 45 | Nombre del trabajador, obligatorio. |
| apellido | Cadena | 45 | Apellido del trabajador, obligatorio. |
| correo_electronico | Cadena | 254 | Correo electrónico con formato válido. |
| telefono | Cadena | 20 | Número de teléfono. Admite prefijo internacional. |
| nombre_de_usuario | Cadena | 45 | Nombre de usuario para iniciar sesión, único. |
| contrasena_hash | Cadena | 255 | Hash seguro de la contraseña. No contiene la contraseña original. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio asociado. |

Los nombres de usuario deberán ser únicos entre administradores y trabajadores si ambos utilizan el mismo formulario de inicio de sesión. Esta restricción deberá garantizarse al registrar usuarios. Los permisos específicos de cada tipo de usuario quedan pendientes de definición.

### Categoria (`categorias`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_categoria | Entero | – | PK. Identificador único, mayor que cero. |
| nombre | Cadena | 45 | Nombre de la categoría, obligatorio y único dentro del negocio. |
| imagen | Binario | Variable | Imagen de la categoría, opcional. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio al que pertenece la categoría. |

### Producto (`productos`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_producto | Entero | – | PK. Identificador único, mayor que cero. |
| nombre | Cadena | 45 | Nombre del producto, obligatorio. |
| precio | Decimal | 12,2 | Precio unitario de venta en pesos argentinos, mayor que cero. |
| stock | Entero | – | Cantidad disponible, mayor o igual a cero. |
| stock_minimo | Entero | – | Cantidad mínima establecida, mayor o igual a cero. |
| imagen | Binario | Variable | Imagen del producto, opcional. |
| id_categoria | Entero | – | FK. Categoría del producto. Puede ser nulo si queda con categoría indeterminada. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio al que pertenece el producto. |

El producto conserva su asociación con el negocio aunque se elimine su categoría. Si tiene una categoría, esta debe pertenecer al mismo negocio. La alerta de stock se genera cuando `stock <= stock_minimo`.

### Venta (`ventas`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_venta | Entero | – | PK. Identificador único, mayor que cero. |
| fecha | Fecha y hora | – | Fecha y hora en que se confirma la venta. |
| total | Decimal | 14,2 | Importe total de la venta, mayor que cero, calculado a partir de los subtotales. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio donde se realiza la venta. |
| administrador_dni | Cadena | 8 | FK. DNI del administrador que registra la venta, nulo si la registra un trabajador. |
| trabajador_dni | Cadena | 8 | FK. DNI del trabajador que registra la venta, nulo si la registra un administrador. |

Cada venta se asocia a un solo usuario que pertenece al negocio: se completa exactamente uno de los dos campos de DNI.

### DetalleVenta (`detalle_venta`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_detalle | Entero | – | PK. Identificador único, mayor que cero. |
| id_venta | Entero | – | FK. Venta a la que corresponde el detalle. |
| id_producto | Entero | – | FK. Producto vendido, perteneciente al mismo negocio que la venta. |
| nombre_producto | Cadena | 45 | Nombre del producto al momento de la venta. |
| cantidad | Entero | – | Cantidad de unidades vendidas, mayor que cero. |
| precio_unitario | Decimal | 12,2 | Precio por unidad al momento de la venta, mayor que cero. |
| subtotal | Decimal | 14,2 | Importe calculado multiplicando la cantidad por el precio unitario. |

Cada venta debe contener al menos un detalle. El nombre, el precio unitario y la cantidad registrados en el detalle no se modifican cuando cambian los datos del producto.

### Gasto (`gastos`)

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_gasto | Entero | – | PK. Identificador único, mayor que cero. |
| descripcion | Cadena | 255 | Descripción del gasto, obligatoria (por ejemplo, alquiler). |
| fecha | Fecha | – | Fecha en que se realizó el gasto. |
| monto | Decimal | 14,2 | Importe del gasto en pesos argentinos, mayor que cero. |
| negocio_cuit | Cadena | 11 | FK. CUIT del negocio al que corresponde el gasto. |

## 2. Estructuras de datos de uso temporal y reportes

Estas estructuras se utilizan durante las operaciones del sistema. No requieren tablas propias en la base de datos para el alcance actual.

### Carrito

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| negocio_cuit | Cadena | 11 | Negocio al que pertenecen los productos del carrito. |
| items | Lista de ItemCarrito | Variable | Productos agregados; puede estar vacía antes de confirmar la venta. |
| total | Decimal | 14,2 | Suma de los subtotales; mayor o igual a cero. |

### ItemCarrito

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| id_producto | Entero | – | Identificador del producto seleccionado. |
| nombre_producto | Cadena | 45 | Nombre del producto seleccionado. |
| cantidad | Entero | – | Unidades solicitadas, mayores que cero y no superiores al stock disponible en total por producto. |
| precio_unitario | Decimal | 12,2 | Precio por unidad que se aplicará a la venta. |
| subtotal | Decimal | 14,2 | Cantidad multiplicada por precio unitario. |

Al confirmar la venta se verifica nuevamente el stock y se guardan los detalles definitivos. El carrito no descuenta stock por sí solo.

### ResumenIngresosEgresos

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| negocio_cuit | Cadena | 11 | Negocio consultado. |
| fecha_desde | Fecha | – | Fecha inicial del período. |
| fecha_hasta | Fecha | – | Fecha final del período, igual o posterior a la inicial. |
| ingresos | Decimal | 16,2 | Suma de los totales de ventas confirmadas en el período, mayor o igual a cero. |
| egresos | Decimal | 16,2 | Suma de los gastos registrados en el período, mayor o igual a cero. |
| balance | Decimal | 16,2 | Diferencia entre ingresos y egresos. Puede ser positiva, negativa o cero. |

### ReporteVentas

| Atributo | Tipo | Longitud | Descripción y dominio |
|---|---|---|---|
| negocio_cuit | Cadena | 11 | Negocio consultado. |
| fecha_desde | Fecha | – | Fecha inicial del período. |
| fecha_hasta | Fecha | – | Fecha final del período, igual o posterior a la inicial. |
| ventas | Lista de Venta | Variable | Ventas del período con sus detalles; puede estar vacía. |
| cantidad_ventas | Entero | – | Número de ventas del período, mayor o igual a cero. |
| total_ventas | Decimal | 16,2 | Suma de los importes de las ventas del período, mayor o igual a cero. |

Las consultas por fecha incluyen ambos extremos del período. Los importes de los reportes se calculan a partir de los datos almacenados.

## 3. Relaciones entre entidades

| Entidades | Cardinalidad | Descripción |
|---|---|---|
| Provincia → Localidad | 1:N | Una provincia puede tener varias localidades. |
| Localidad → Negocio | 1:N | Una localidad puede tener varios negocios. |
| Negocio → AdministradorSistema | 1:N | Un negocio puede tener varios administradores. |
| Negocio → TrabajadorNegocio | 1:N | Un negocio puede tener varios trabajadores. |
| Negocio → Categoria | 1:N | Un negocio puede tener varias categorías. |
| Negocio → Producto | 1:N | Un negocio puede tener varios productos. |
| Categoria → Producto | 1:N | Una categoría puede tener varios productos; un producto puede tener una categoría o ninguna. |
| Negocio → Venta | 1:N | Un negocio puede registrar varias ventas. |
| AdministradorSistema → Venta | 1:N | Un administrador puede registrar varias ventas. Su asociación es opcional si vende un trabajador. |
| TrabajadorNegocio → Venta | 1:N | Un trabajador puede registrar varias ventas. Su asociación es opcional si vende un administrador. |
| Venta → DetalleVenta | 1:N | Una venta contiene uno o más detalles. |
| Producto → DetalleVenta | 1:N | Un producto puede aparecer en varios detalles de venta. |
| Negocio → Gasto | 1:N | Un negocio puede registrar varios gastos. |

## 4. Definición de estructuras

Se utiliza la notación del material de diccionario de datos: `@` identifica la clave primaria, `+` une componentes, `()` indica un dato opcional, `[a | b]` indica selección y `vi{elemento}vf` indica repetición. `N` representa una cantidad máxima no establecida.

```text
Provincia = @id_provincia + nombre
Localidad = @id_localidad + nombre + id_provincia
Negocio = @cuit + nombre + direccion + clave_de_acceso_hash + id_localidad

AdministradorSistema = @dni + nombre + apellido + correo_electronico
                     + telefono + nombre_de_usuario + contrasena_hash + negocio_cuit
TrabajadorNegocio = @dni + nombre + apellido + correo_electronico
                  + telefono + nombre_de_usuario + contrasena_hash + negocio_cuit

Categoria = @id_categoria + nombre + (imagen) + negocio_cuit
Producto = @id_producto + nombre + precio + stock + stock_minimo
         + (imagen) + (id_categoria) + negocio_cuit

Venta = @id_venta + fecha + total + negocio_cuit
      + [administrador_dni | trabajador_dni]
DetalleVenta = @id_detalle + id_venta + id_producto + nombre_producto
             + cantidad + precio_unitario + subtotal
VentaCompleta = Venta + 1{DetalleVenta}N
Gasto = @id_gasto + descripcion + fecha + monto + negocio_cuit

ItemCarrito = id_producto + nombre_producto + cantidad + precio_unitario + subtotal
Carrito = negocio_cuit + 0{ItemCarrito}N + total
ResumenIngresosEgresos = negocio_cuit + fecha_desde + fecha_hasta + ingresos + egresos + balance
ReporteVentas = negocio_cuit + fecha_desde + fecha_hasta
              + 0{VentaCompleta}N + cantidad_ventas + total_ventas
```

## 5. Consideraciones para el modelo de base de datos

- Los tipos de datos previstos en MariaDB son `INT` (enteros), `VARCHAR` o `CHAR` (cadenas), `DECIMAL` (importes), `DATE` (fechas), `DATETIME` (fecha y hora) y `LONGBLOB` (imágenes, según el diseño actual).
- Se propone utilizar identificadores numéricos para provincias, localidades, categorías y productos en lugar de sus nombres como claves primarias. Esto permite modificar los nombres sin perder las relaciones. Los tamaños de campos, la moneda en pesos argentinos y las precisiones decimales son propuestas de diseño.
- Los campos de DNI y CUIT se almacenarán como cadenas porque son identificadores y no se utilizan para cálculos.
- Al eliminar una categoría, se propone representar la categoría indeterminada mediante un valor nulo en `id_categoria`. Si se elige eliminar sus productos, primero se verifica que ninguno esté asociado a ventas. La operación no debe dejar cambios parciales.
- Las contraseñas y la clave de acceso del negocio se almacenarán como hashes. No se guardarán en texto plano.
- El registro de ventas, sus detalles y el descuento de stock se realizarán en una misma transacción.
- Las entidades Venta, DetalleVenta y Gasto, los nuevos identificadores, el stock mínimo y las asociaciones adicionales deberán reflejarse en el modelo de MySQL Workbench. Las referencias al usuario que registra una venta y el nombre histórico del producto se proponen para conservar la trazabilidad.
- Se mantienen las dos tablas de usuarios del diseño actual. La unicidad del nombre de usuario entre ellas y la asignación de permisos deberán resolverse antes de implementar la autenticación.
- Queda por definir cómo se configura el stock mínimo, qué datos personales son opcionales, el límite de tamaño de las imágenes y la función del botón «Actualizar base de datos».

## Material de referencia

- Diccionario de Datos – Ejemplo Caso Hotel, Ingeniería de Software I (páginas 2 a 4).
- Diccionario de datos (material sobre datos elementales, estructuras, dominios e identificadores, páginas 2 a 9).
- Resolución – Club Ecuestre (ejemplo de requerimientos).
