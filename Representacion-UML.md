# Modelo Relacional (Diagrama en Texto)

```text
CLIENTE                  VENTA                   DETALLE_VENTA               PRODUCTO                   PROVEEDOR
+-------------------+    +-------------------+   +-----------------------+   +----------------------+   +-----------------------+
| ID_CLIENTE   {PK} |    | ID_VENTA     {PK} |   | ID_VENTA     {PK, FK} |   | ID_PRODUCTO     {PK} |   | ID_PROVEEDOR     {PK} |
| NOMBRE_COMPLETO   |1--*| FECHA_HORA        |1-*| ID_PRODUCTO  {PK, FK} |*-1| NOMBRE               |*-1| NOMBRE_DISTRIBUIDOR   |
| CELULAR           |    | MONTO_TOTAL       |   | CANTIDAD              |   | PRECIO_AL_MENOR      |   | CELULAR               |
+-------------------+    | TIPO_PAGO         |   | PRECIO_UNITARIO       |   | STOCK_ACTUAL         |   +-----------------------+
                         | ID_CLIENTE   {FK} |   | SUBTOTAL              |   | PRECIO_ULTIMA_COMPRA |
                         | ID_EMPLEADO  {FK} |   +-----------------------+   | ID_PROVEEDOR    {FK} |
                         +-------------------+                               +----------------------+
                                   |
                                   *
                                   |
                                   1
                         +-------------------+
                         | EMPLEADO          |
                         +-------------------+
                         | ID_EMPLEADO  {PK} |
                         | NOMBRE_EMPLEADO   |
                         +-------------------+
```