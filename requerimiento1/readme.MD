# Requerimiento 1 - Componentes básicos de una base de datos relacional

## Elementos fundamentales

Este requerimiento muestra los **elementos fundamentales de una BD relacional**:

- **Tablas**: `clientes`, `pedidos`
- **Campos**: `id_cliente`, `nombre`, `direccion`, etc.
- **Registros**: filas con datos reales.
- **PK**: `id_cliente`, `id_pedido`
- **FK**: `id_cliente` en `pedidos` que referencia a `clientes`.

## Código SQL

```sql
DROP DATABASE IF EXISTS ejemplo1;
CREATE DATABASE ejemplo1;
USE ejemplo1;


CREATE TABLE Clientes
(
  id_cliente         INT          NOT NULL AUTO_INCREMENT,
  nombre_cliente     VARCHAR(64)  NOT NULL,
  direccion          VARCHAR(128) NOT NULL,
  correo_electronico VARCHAR(128) NOT NULL,
  telefono           VARCHAR(16)  NOT NULL,
  PRIMARY KEY (id_cliente)
);

ALTER TABLE Clientes
  ADD CONSTRAINT UQ_correo_electronico UNIQUE (correo_electronico);

CREATE TABLE Pedidos
(
  id_pedido    INT      NOT NULL AUTO_INCREMENT,
  fecha_pedido DATETIME NOT NULL,
  id_cliente   INT      NOT NULL,
  PRIMARY KEY (id_pedido)
);

ALTER TABLE Pedidos
  ADD CONSTRAINT FK_Clientes_TO_Pedidos
    FOREIGN KEY (id_cliente)
    REFERENCES Clientes (id_cliente);

INSERT INTO Clientes (nombre_cliente, direccion, correo_electronico, telefono) VALUES
('Juan Perez', 'Calle Falsa 123', 'k4F5M@example.com', '1234567890'),
('Maria Gomez', 'Avenida Siempre Viva 742', '1QhZ0@example.com', '9876543210'),
('Carlos Sanchez', 'Boulevard de los Sueños Rotos 456', 'WwM0D@example.com', '5555555555');

INSERT INTO Pedidos (fecha_pedido, id_cliente) VALUES
('2023-10-01 10:00:00', 1),
('2023-10-02 11:30:00', 2),
('2023-10-03 14:15:00', 1),
('2023-10-04 09:45:00', 3),
('2023-10-05 16:20:00', 2),
('2023-10-06 12:10:00', 1),
('2023-10-07 13:00:00', 3),
('2023-10-08 15:30:00', 2),
('2023-10-09 11:15:00', 1),
('2023-10-10 10:50:00', 3);
```


## 🛠️ Ejemplo de consulta

```sql
SELECT p.id_pedido, p.fecha, c.nombre
FROM pedidos p
JOIN clientes c ON p.id_cliente = c.id_cliente
WHERE c.id_cliente = 1;
```
