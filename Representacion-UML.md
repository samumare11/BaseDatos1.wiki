# Modelo Relacional (Diagrama en Texto)

```text
CLIENTE                 VENTA                  DETALLE_VENTA               PRODUCTO                PROVEEDOR
+------------------+    +------------------+   +-----------------------+   +-------------------+   +-----------------------+
| id_cliente {PK}  |    | id_venta    {PK} |   | id_venta    {PK, FK}  |   | id_producto  {PK} |   | id_proveedor     {PK} |
| nombre_completo  |1--*| fecha_hora       |1-*| id_producto {PK, FK}  |*-1| nombre            |*-1| nombre_distribuidor   |
| celular          |    | monto_total      |   | cantidad              |   | precio_al_menor   |   | celular               |
+------------------+    | tipo_pago        |   | precio_unitario       |   | stock_actual      |   +-----------------------+
                        | id_cliente  {FK} |   | subtotal              |   | precio_u_compra   |
                        | id_empleado {FK} |   +-----------------------+   | id_proveedor {FK} |
                        +------------------+                               +-------------------+
                                 |
                                 *
                                 |
                                 1
                        +------------------+
                        | EMPLEADO         |
                        +------------------+
                        | id_empleado {PK} |
                        | nombre_empleado  |
                        +------------------+
```