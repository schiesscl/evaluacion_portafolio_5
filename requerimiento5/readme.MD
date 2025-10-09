# 5 - Modelado y esquema para tienda en línea

## Propósito

Diagrama ER y esquema SQL completo (baja complejidad) que incluye entidades: clientes, productos, pedidos, pedido_detalle, métodos de pago.

## Archivo

```sql
-- Active: 1755735032767@@127.0.0.1@3306@requerimiento4
DROP DATABASE IF EXISTS requerimiento4;
CREATE DATABASE requerimiento5;
USE requerimiento5;


CREATE TABLE Clientes
(
  id_cliente         INT          NOT NULL AUTO_INCREMENT,
  nombre_cliente     VARCHAR(128) NOT NULL,
  correo_electronico VARCHAR(128) NOT NULL,
  direccion          VARCHAR(255) NOT NULL,
  telefono           VARCHAR(16)  NOT NULL,
  PRIMARY KEY (id_cliente)
);

ALTER TABLE Clientes
  ADD CONSTRAINT UQ_correo_electronico UNIQUE (correo_electronico);

CREATE TABLE Detalle_pedido
(
  id_detalle      INT           NOT NULL AUTO_INCREMENT,
  id_pedido       INT           NOT NULL,
  id_producto     INT           NOT NULL,
  cantidad        INT           NOT NULL DEFAULT 1,
  precio_unitario DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (id_detalle)
);

CREATE TABLE Metodos_pago
(
  id_metodo          INT          NOT NULL AUTO_INCREMENT,
  tipo               VARCHAR(56)  NOT NULL,
  descripcion_metodo VARCHAR(200) NOT NULL,
  PRIMARY KEY (id_metodo)
);

CREATE TABLE Pedidos
(
  id_pedido     INT                                                 NOT NULL AUTO_INCREMENT,
  id_cliente    INT                                                 NOT NULL,
  id_metodo     INT                                                 NOT NULL,
  fecha_pedido  DATETIME                                            NOT NULL DEFAULT CURRENT_TIMESTAMP,
  total_pedido  DECIMAL(10,2)                                       NOT NULL,
  estado_pedido ENUM('Pendiente','Procesado','Enviado','Cancelado') NULL     DEFAULT 'Pendiente',
  PRIMARY KEY (id_pedido)
);

CREATE TABLE Productos
(
  id_producto     INT           NOT NULL AUTO_INCREMENT,
  nombre_producto VARCHAR(152)  NOT NULL,
  descripcion     TEXT          NOT NULL,
  precio_producto DECIMAL(10,2) NOT NULL,
  stock           INT           NOT NULL DEFAULT 0,
  PRIMARY KEY (id_producto)
);

ALTER TABLE Pedidos
  ADD CONSTRAINT FK_Clientes_TO_Pedidos
    FOREIGN KEY (id_cliente)
    REFERENCES Clientes (id_cliente)
    ON DELETE RESTRICT
    ON UPDATE CASCADE;

ALTER TABLE Pedidos
  ADD CONSTRAINT FK_Metodos_pago_TO_Pedidos
    FOREIGN KEY (id_metodo)
    REFERENCES Metodos_pago (id_metodo)
    ON DELETE RESTRICT
    ON UPDATE CASCADE;

ALTER TABLE Detalle_pedido
  ADD CONSTRAINT FK_Pedidos_TO_Detalle_pedido
    FOREIGN KEY (id_pedido)
    REFERENCES Pedidos (id_pedido)
    ON DELETE CASCADE
    ON UPDATE CASCADE;

ALTER TABLE Detalle_pedido
  ADD CONSTRAINT FK_Productos_TO_Detalle_pedido
    FOREIGN KEY (id_producto)
    REFERENCES Productos (id_producto)
    ON DELETE RESTRICT
    ON UPDATE CASCADE;

```
