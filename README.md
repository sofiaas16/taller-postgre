# Taller – Diseño de Base de Datos en PostgreSQL

## Creación de Contenedor PostgreSQL
```bash
docker run -d --name postgres_container -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -e POSTGRES_DB=miscompras -p 5433:5432 -v pgdata:/var/lib/postgresql/data --restart=unless-stopped postgres:15

## Conexión al contenedor de Docker
docker exec -it postgres_container bash
psql -h localhost -U admin -d miscompras -W



CREATE TABLE clientes (
    id VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(40) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    celular NUMERIC(10,0),
    direccion VARCHAR(80),
    correo_electronico VARCHAR(70)
);

CREATE TABLE categorias (
    id_categoria INT PRIMARY KEY,   
    descripcion VARCHAR(45) NOT NULL,
    estado SMALLINT
);

CREATE TABLE productos (
    id_producto INT PRIMARY KEY,
    nombre VARCHAR(45) NOT NULL,
    id_categoria INT NOT NULL,
    codigo_barras VARCHAR(150),
    precio_venta NUMERIC(16,2),
    cantidad_stock INT,
    estado SMALLINT,
    CONSTRAINT fk_categoria FOREIGN KEY (id_categoria) 
        REFERENCES categorias (id_categoria)
);

CREATE TABLE compras (
    id_compra INT PRIMARY KEY,
    id_cliente VARCHAR(20) NOT NULL,
    fecha TIMESTAMP,
    medio_pago CHAR(1),
    comentario VARCHAR(300),
    estado CHAR(1),
    CONSTRAINT fk_cliente FOREIGN KEY (id_cliente) 
        REFERENCES clientes (id)
);

CREATE TABLE compras_productos (
    id_compra INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT,
    total NUMERIC(16,2),
    estado SMALLINT,
    PRIMARY KEY (id_compra, id_producto),
    CONSTRAINT fk_compra FOREIGN KEY (id_compra) 
        REFERENCES compras (id_compra),
    CONSTRAINT fk_producto FOREIGN KEY (id_producto) 
        REFERENCES productos (id_producto)
);



## Insertando Datos:
INSERT INTO categorias VALUES
(1, 'Bebidas', 1),
(2, 'Snacks', 1),
(3, 'Lácteos', 1);

INSERT INTO clientes VALUES
('C001', 'Adrian', 'Ruiz', 3001234567, 'Calle 10 #8-31', 'adrian.bobo@email.com'),
('C002', 'Danilo', 'Mocos', 3159876543, 'Carrera 15 #3-09', 'dantestupid@email.com');

INSERT INTO productos VALUES
(1, 'Coca Cola 1L', 1, '1234567890123', 3500.00, 50, 1),
(2, 'Papas Fritas 100g', 2, '2345678901234', 2500.00, 30, 1),
(3, 'Leche Entera 1L', 3, '3456789012345', 4000.00, 20, 1);

INSERT INTO compras VALUES
(101, 'C001', '2025-08-15 10:30:00', 'E', 'Compra en efectivo', 'A'),
(102, 'C002', '2025-08-15 11:00:00', 'T', 'Pago con tarjeta', 'A');

INSERT INTO compras_productos VALUES
(101, 1, 2, 7000.00, 1),
(101, 2, 1, 2500.00, 1),
(102, 3, 3, 12000.00, 1);
