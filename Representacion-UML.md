-- 1. TABLA CLIENTE
CREATE TABLE CLIENTE (
    id_cliente VARCHAR(20) PRIMARY KEY,
    nombre_completo VARCHAR(100) NOT NULL,
    celular VARCHAR(15)
);

-- 2. TABLA EMPLEADO
CREATE TABLE EMPLEADO (
    id_empleado VARCHAR(20) PRIMARY KEY,
    nombre_empleado VARCHAR(100) NOT NULL
);

-- 3. TABLA PROVEEDOR
CREATE TABLE PROVEEDOR (
    id_proveedor VARCHAR(20) PRIMARY KEY,
    nombre_distribuidor VARCHAR(100) NOT NULL,
    celular VARCHAR(15)
);

-- 4. TABLA PRODUCTO
CREATE TABLE PRODUCTO (
    id_producto VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio_al_menor DECIMAL(10,2) NOT NULL,
    stock_actual INT NOT NULL DEFAULT 0,
    precio_ultima_compra DECIMAL(10,2),
    id_proveedor VARCHAR(20),
    FOREIGN KEY (id_proveedor) REFERENCES PROVEEDOR(id_proveedor) ON DELETE RESTRICT
);

-- 5. TABLA VENTA
CREATE TABLE VENTA (
    id_venta VARCHAR(20) PRIMARY KEY,
    fecha_hora DATETIME DEFAULT CURRENT_TIMESTAMP,
    monto_total DECIMAL(10,2) NOT NULL,
    tipo_pago VARCHAR(20) NOT NULL,
    id_cliente VARCHAR(20),
    id_empleado VARCHAR(20) NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES CLIENTE(id_cliente) ON DELETE SET NULL,
    FOREIGN KEY (id_empleado) REFERENCES EMPLEADO(id_empleado) ON DELETE RESTRICT
);

-- 6. TABLA DETALLE DE VENTA
CREATE TABLE DETALLE_VENTA (
    id_venta VARCHAR(20),
    id_producto VARCHAR(20),
    cantidad INT NOT NULL,
    precio_unitario DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (id_venta, id_producto),
    FOREIGN KEY (id_venta) REFERENCES VENTA(id_venta) ON DELETE CASCADE,
    FOREIGN KEY (id_producto) REFERENCES PRODUCTO(id_producto) ON DELETE RESTRICT
);