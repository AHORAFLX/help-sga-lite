# SGA Lite - Salidas Manuales

## Salidas Manuales

  

## Objetivo

Realizar una salida rápida de un artículo en almacén, disminuyendo así su stock en la cantidad introducida.

  

Notas a tener en cuenta:

  * El artículo leído saldrá del almacén con el que hemos entrado en la aplicación

  

### Pantalla Salidas

Introducción de los datos del artículo.

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras de ubicación: (Con Multiubicación visible) código de barras de la ubicación donde vamos a realizar la salida
  * Ubicación: (Con multiubicación visible) Lista de ubicaciones, saldrá la ubicación valor de código leído en el campo anterior o podemos seleccionarla. Obligado
  * Lectura Código de Barras: Código de Barras del artículo
  * Artículo: Lista de artículos, saldrá el artículo leído en el campo anterior o podemos seleccionarlo, si el artículo no existe en la ubicación dará un error. Obligatorio
  * Lote: (Artículo con lote. Visible) seleccionaremos el lote que estamos sacando, debe existir en la ubicación Obligado
  * Número de serie: (Artículo con número de serie. Visible) seleccionaremos el número de serie que estamos sacando, debe existir en la ubicación Obligado
  * Color (Propiedad P1): (Artículo con Propiedad P1 definida. Visible), Lista de colores. Se rellenará si el código de barras tiene información de P1, sino se selecciona por el usuario, sino existe en la ubicación emitirá un error. Obligatorio.
  * Talla (PropiedadP2): (Artículo con Propiedad P2 definida. Visible), Lista de Tallas. Se rellenará si el código de barras tiene información de P2, sino se selecciona por el usuario, sino existe en la ubicación emitirá un error. Obligatorio.
  * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1 , si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
  * Cantidad: Cantidad de artículo que hemos contado. Este campo es Obligado, No dejará sacar más cantidad de la existente en la ubicación.
  * Stock Ubicación: Indica el stock en la ubicación seleccionada para el articulo,lote y/o propiedades.Sólo lectura
  * Stock: Indica el stock en el almacén para el articulo,lote y/o propiedades.Sólo lectura

Botonera:

  * Confirmar: Crea un movimiento de salida en el almacén para el artículo leído restando al stock la cantidad introducida. Si no existiera el artículo en la ubicación daría un error
  * Home: Nos lleva al menú principal

  

![](../../docs_assets/images/tCtu_fIauOlIhLj4aKFXeXWVFGos-lwPWg.png)