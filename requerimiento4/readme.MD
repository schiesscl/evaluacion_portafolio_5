# 4 - DDL: Definición de datos y mantenimiento de objetos

## Propósito

Ejemplos de creación y modificación de objetos estructurales: tablas, índices, alteraciones.

## Archivo

```sql
DROP DATABASE IF EXISTS requerimiento3;
CREATE DATABASE requerimiento4;
USE requerimiento4;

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

## Código DDL

```sql
-- Crear tabla empleados
CREATE TABLE IF NOT EXISTS Empleados (
    id_empleado INT AUTO_INCREMENT PRIMARY KEY,
    nombre_empleado VARCHAR(100) NOT NULL,
    cargo VARCHAR(80),
    salario INT NOT NULL,
    fecha_ingreso DATE NOT NULL,
    correo_electronico VARCHAR(128) UNIQUE
);

-- Crear índice para búsquedas por cargo
CREATE INDEX idx_empleados_cargo ON empleados(cargo);

-- Alter table: agregar columna departamento
ALTER TABLE empleados
ADD COLUMN departamento VARCHAR(80) DEFAULT 'Operaciones';

-- Modificar columna (ejemplo cambiar tamaño)
ALTER TABLE empleados
MODIFY COLUMN nombre_empleado VARCHAR(150) NOT NULL;

-- Eliminar índice
DROP INDEX idx_empleados_cargo ON empleados;

-- Eliminar tabla (uso con precaución)
DROP TABLE IF EXISTS empleados;
```
