# 3 - Ejemplos de DML (INSERT, UPDATE, DELETE)

## Propósito

Mostrar cómo modificar datos en la base: inserciones, actualizaciones y borrados.

## Código SQL

```sql
DROP DATABASE IF EXISTS requerimiento2;
CREATE DATABASE requerimiento2;
USE requerimiento2;



CREATE TABLE Clientes
(
  id_cliente         INT          NOT NULL AUTO_INCREMENT,
  nombre_cliente     VARCHAR(64)  NOT NULL,
  direccion          VARCHAR(128) NOT NULL,
  correo_electronico VARCHAR(128) NOT NULL,
  telefono           VARCHAR(16)  NOT NULL,
  fecha_registro     DATETIME     NOT NULL,
  PRIMARY KEY (id_cliente)
);

ALTER TABLE Clientes
  ADD CONSTRAINT UQ_correo_electronico UNIQUE (correo_electronico);

CREATE TABLE Pedidos
(
  id_pedido     INT                                       NOT NULL AUTO_INCREMENT,
  id_cliente    INT                                       NOT NULL,
  total_pedido  INT                                       NOT NULL DEFAULT 0,
  fecha_pedido  DATETIME                                  NOT NULL,
  estado_pedido ENUM('Pendiente','Procesado','Cancelado') NOT NULL,
  PRIMARY KEY (id_pedido)
);

ALTER TABLE Pedidos
  ADD CONSTRAINT FK_Clientes_TO_Pedidos
    FOREIGN KEY (id_cliente)
    REFERENCES Clientes (id_cliente);



INSERT INTO Clientes (nombre_cliente, direccion, correo_electronico, telefono, fecha_registro) VALUES
('Juan Perez', 'Calle Falsa 123', 'xK5X0@example.com', '1234567890', '2023-10-01 10:00:00'),
('Maria Gomez', 'Avenida Siempre Viva 742', 'yjU8o@example.com', '9876543210', '2023-10-02 11:30:00'),
('Carlos Sanchez', 'Boulevard de los Sueños Rotos 456', 'Mq7Eg@example.com', '5555555555', '2023-10-03 14:15:00');


INSERT INTO Pedidos (id_cliente, total_pedido, fecha_pedido, estado_pedido) VALUES
(1, 150, '2023-10-05 09:00:00', 'Pendiente'),
(2, 200, '2023-10-06 10:30:00', 'Procesado'),
(1, 300, '2023-10-07 12:45:00', 'Cancelado'),
(3, 400, '2023-10-08 15:20:00', 'Pendiente'),
(2, 250, '2023-10-09 16:50:00', 'Procesado'),
(1, 350, '2023-10-10 18:10:00', 'Pendiente'),
(3, 450, '2023-10-11 19:30:00', 'Cancelado'),
(2, 300, '2023-10-12 20:55:00', 'Procesado'),
(1, 400, '2023-10-13 22:15:00', 'Pendiente'),
(3, 500, '2023-10-14 23:40:00', 'Procesado'),
(2, 275, '2023-10-15 01:05:00', 'Pendiente');
```

## Ejemplos DML

```sql
-- INSERT: agregar nuevo cliente
INSERT INTO Clientes (nombre_cliente, direccion, correo_electronico, telefono, fecha_registro) VALUES
('Carlos Diaz', 'Av. Central 45, Piso 3', 'carlos.diaz@example.com', '5555555555', '2025-09-17');

-- INSERT: agregar un pedido para el nuevo cliente (suponiendo id autogenerado)
INSERT INTO pedidos (id_cliente, total_pedido, fecha_pedido, estado_pedido) VALUES
((SELECT id_cliente FROM clientes WHERE correo_electronico = 'carlos.diaz@example.com'), 0, '2025-09-17 10:00:00', 'Pendiente');

-- UPDATE: actualizar la dirección de un cliente
UPDATE clientes
SET direccion = 'Av. Nueva 77, Piso 2'
WHERE correo_electronico = 'carlos.diaz@example.com';

-- UPDATE: marcar un pedido como procesado
UPDATE pedidos
SET estado_pedido = 'Procesado'
WHERE id_pedido = 3; -- ejemplo, modifica según el id real

-- DELETE: eliminar un pedido no procesado (ejemplo)
DELETE FROM pedidos
WHERE estado_pedido = 'Pendiente' AND id_pedido = 7; -- id de ejemplo (ajustar)

-- DELETE seguro: eliminar pedidos antiguos de prueba (ejemplo)
DELETE FROM pedidos
WHERE fecha_pedido < '2020-01-01';
```
