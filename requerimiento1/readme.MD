# Requerimiento 1 - Componentes básicos de una base de datos relacional

## Elementos fundamentales

Este requerimiento muestra los **elementos fundamentales de una BD relacional**:

- **Tablas**: `Clientes`, `Pedidos`
- **Campos**: `id_cliente`, `nombre_cliente`, `direccion`, etc.
- **Registros**: filas con datos reales.
- **PK**: `id_cliente`, `id_pedido`
- **FK**: `id_cliente` en `pedidos` que referencia a `clientes`.

## Código SQL

```sql
DROP DATABASE IF EXISTS requerimiento1;
CREATE DATABASE requerimiento1;
USE requerimiento1;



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


```
