# Tarea 13 Diego Currás

## Ejercicio 1 Tienda Vigo

ESTRUCTURA Y EXISTENCIAS. capturas de la lista de almacenes, de la
configuración de Tienda Vigo, de la ficha de un portátil con el rastreo por números de serie
y del ajuste de inventario aplicado

### Primero lo establecemos como Contacto de ParguelaPLus
![alt text](/2capturas/1-direccionEntrega.png)

### Ahora lo establecemos como almacen
![alt text](/2capturas/2-Almacen%20Nuevo.png)

### Almacenes
![alt text](/2capturas/e1-Almacenes.png)

### Preparamos los productos
En los produtos, debemos de establecer el rastreo de inventario por números de serie.
![alt text](/2capturas/e1Producto.png)

En Configuración -> Ventas, la política de facturación se establecerá en cantidades entregadas.

### Inventario Aplicado
![alt text](/2capturas/e1Inventario%20aplicado.png)


## EJERCICIO 2. 

COBROS Y PAGOS. capturas de la lista de facturas de cliente y de la de
proveedor con las columnas Importe adeudado y Estado del pago, donde se vea cada
factura con su número o referencia; de la F2026-0103 con el cobro parcial y el importe
adeudado; y de la factura del alquiler con su pago.

Clientes
![alt text](/2capturas/e2Clientes.png)


Proveedores - El alquiler con la retención de IRPF.
![alt text](/2capturas/e2PagoProveedoresAlquiler.png)

Proveedores
![alt text](/2capturas/e2pROVEEDORES.png)


## EJERCICIO 3. COMPRA. 

capturas del pedido de compra antes y después de facturar,
donde se vean las columnas Recibido y Facturado y los botones inteligentes de la parte
superior; de la recepción validada con los tres números de serie; y de la factura del
proveedor con su referencia y su estado del pago.

Pedido de COmpra
![alt text](/2capturas/e3Pedido.png)

Recepciçon
![alt text](/2capturas/e3Recepcion.png)

Factura del Proveedor y Pago
![alt text](/2capturas/e3Factura.png)


## EJERCICIO 4. 

VENTA Y RASTREABILIDAD. capturas de la lista de pedidos de venta con las
columnas Estado de la entrega y Estado de la factura; del pedido con sus dos entregas, ,
del albarán WH/OUT/00001 hecho con el mensaje de la entrega parcial en el historial, de las
facturas F2026-0107 y F2026-0108 y de la trazabilidad de HW001-0001 y HW001-0003. Añade
una captura de Inventario → Informes → Stock filtrada por HW-001 y agrupada por
número de serie, donde se vean los que quedan en el almacén




## EJERCICIO 5. TRASLADOS.

capturas de los dos traslados internos hechos (el de 5 unidades,
con el mensaje de la entrega parcial en el historial, y el de 3) y del informe de existencias
agrupado por ubicación.


## Incidencias
 Fecha | Explicación | Problema | Solución |
| :--- | :--- | :--- | :--- |
| 20-11-2026 | Me confundí con el correo de entrada de odoo. | Pensaba que era el que se puso en el env | No hubo solución, empecé la base de datos desde 0. |
| 30-11-2026 | Datos duplicados | Resulta, que mientras importaba datos, estaba haciendo pruebas de importación y sin querer forcé ciertas columnas, las cuales a futuro resultarían ser duplicados | Borré las duplicaciones antes de realizar ninguna acción con estos duplicados. |
| 01-12-2026 | Servidores Odoo | Cuando trataba de buscar información sobre módulos nuevos para el ejercicio 7, dió la coincidencia de que los servidores de odoo estaban en mantenimiento, por lo que no pude informarme de los módulos cuando podía| Busqué las características por otros medios, como foros e IA, al final me acabé decantando por la opción de Employees porque es la que veía más urgente en una situación real (Aunque la IA me decía Projects) |

## Declaración del uso de IA
 La utilicé para ver los fallos al iniciar el odoo, esto con **chatgpt** en preguntas puntuales.<br>
 La utilicé para poder informarme de los módulos del ejercicio 7 mientras los servidores de Odoo estaban en mantenimiento.