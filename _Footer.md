DELIMITER
//
CREATE PROCEDURE sp_listar_productos_terminados (id_planta INT)
BEGIN
	DECLARE cursor_lista CURSOR FOR SELECT  t.id_producto_terminado, t.descripcion, SUM(c.cantidad) as cantidad_no_muestreada FROM contenido c, presentacion p, producto_terminado t WHERE c.id_presentacion=p.id_presentacion AND p.id_producto_terminado=t.id_producto_terminado AND c.esta_muestreado = 0
GROUP BY t.id_producto_terminado;
END


DELIMITER
//
CREATE PROCEDURE sp_listar_laboratorios (id_planta INT)
BEGIN
	DECLARE cursor_lista CURSOR FOR SELECT id_laboratorio, nombre_laboratorio FROM laboratorio;
END

DELIMITER
//
CREATE PROCEDURE sp_registrar_muestra(idmuestra INT,fch_crea DATE, laboratorio INT, planta INT, fch_muestreo DATE, ot VARCHAR(20),cantidad_total DOUBLE, esta TINYINT(1), id_orden_retiro INT)
BEGIN
	INSERT INTO muestra (id_muestra,id_planta,id_laboratorio,fecha_creacion,fecha_muestreado,ot,cantidad_total,esta_muestreado,id_orden_retiro) VALUES (idmuestra, planta, laboratorio, fch_crea, fch_muestreo, ot, cantidad_total, esta, id_orden_retiro);
END


DELIMITER
//
CREATE PROCEDURE sp_registrar_muestreo (id_lote VARCHAR(20), id_presentacion VARCHAR(20), id_muestra INT, cantidad DOUBLE)
BEGIN
	INSERT INTO muestreo VALUES (id_lote,id_presentacion,id_muestra,cantidad);
END


