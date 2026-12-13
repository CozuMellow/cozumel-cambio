# cozumel-cambio

Tipo de cambio de **casa de cambio** en Cozumel para la guía **Cozumel Like a Local · CozuMellow**.

`cambio.json` guarda los precios de **Divisas San Jorge** (casa de cambio) en su sucursal de
Cozumel (la 151, con la 55 de respaldo; son las que su página muestra en la isla como "Cozumel 3"), tal como los muestra su página [sanjorgecc.com.mx](https://www.sanjorgecc.com.mx/index.php):

- `compra`: pesos que te dan por cada dólar (o euro, etc.) que les vendes. Es el que usa el convertidor de la guía.
- `venta`: pesos que pagas por cada dólar que les compras.
- `actualizado`: fecha y hora en que San Jorge publicó esos precios.

Se actualiza **cada hora** con GitHub Actions (`.github/workflows/actualizar.yml`), que ejecuta
`actualizar_cambio.py` y solo hace commit si cambió algún precio o la fecha.
Antes de guardar, compara el promedio compra/venta de San Jorge con el precio de referencia del dólar
(Banco Central Europeo vía Frankfurter; respaldo ExchangeRate-API). Si se aleja más de 15 %, no guarda nada,
se queda el último precio bueno y la ejecución de GitHub Actions marca error.
El tipo de cambio es informativo: en ventanilla puede variar durante el día.
