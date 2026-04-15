# SGA Lite - Regularización de Ubicaciones

## Regularización de ubicaciones

## Objetivo

Dejar la ubicación con los stocks correspondientes a los artículos leídos.

  

Notas a tener en cuenta:

  * Este menú sólo saldrá si el almacén en el que hemos entrado es multiubicación
  * Las lecturas no modifican el ERP, sólo si al final se regulariza se modificarán los stocks de la ubicación
  * Si al regularizar, hay artículos no leídos que existen en la ubicación, quedarán con stock 0 en dicha ubicación
  * Si nos salimos de la regularización sin haber regularizado, las lecturas realizadas se perderán.

  

### Pantalla de selección de Ubicación

Seleccionamos aquí la ubicación que queremos regularizar

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras de ubicación: código de barras de la ubicación que queremos regularizar
  * Ubicación: Lista de ubicaciones, saldrá la ubicación correspondiente al valor de código leído en el campo anterior o podemos seleccionarla. Obligado

Tenemos 2 Botones

  * Confirmar: Nos lleva a la siguiente pantalla de información de la Ubicación
  * Home: nos lleva menú principal

  

![](../../docs_assets/images/wMFkwAr-hh3nhkSObCAiqHjZ8nH4B96qOw.png)  

  

### Pantalla de Ubicación

se muestra el contenido de la ubicación que queremos regularizar

Tenemos 4 Botones

  * Lecturas: Nos lleva a la pantalla de introducción de lecturas
  * Volver: vuelve a la pantalla anterior
  * Home: nos lleva menú principal
  * Vaciar: realiza una salida de stocks de todos los artículos contenidos en la ubicación dejando el stock de los artículos en la ubicación a 0.

  

![](../../docs_assets/images/_Kwy4w71Jl29HMkeMXK9kB0mCNofwKAJVA.png)  

  

### Pantalla de Lecturas

Introducción de artículos a regularizar

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras: Código de Barras del artículo
  * Artículo: Lista de artículos, saldrá el artículo leído en el campo anterior o podemos seleccionarlo. Obligatorio
  * Lote: (Artículo con lote. Visible) seleccionaremos el lote que estamos leyendo o podemos crear uno nuevo si no existe. Obligado
  * Número de serie: (Artículo con número de serie. Visible) seleccionaremos el número que estamos leyendo o podemos crear uno nuevo si no existe. Obligado
  * Color (Propiedad P1): (Artículo con Propiedad P1 definida. Visible), Lista de colores. Se rellenará si el código de barras tiene información de P1, en otro caso será seleccionado por el usuario. Obligatorio.
  * Talla (PropiedadP2): (Artículo con Propiedad P2 definida. Visible), Lista de Tallas. Se rellenará si el código de barras tiene información de P2, en otro caso será seleccionado por el usuario. Obligatorio.
  * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1, si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
  * Stock Actual: Cantidad de artículo que hemos contado. Obligado.
  * Stock Almacén: Indica el stock actual en el almacén para el artículo, lote y/o propiedades. Sólo lectura
  * Stock Ubicación: Indica el stock actual en el almacén y la ubicación seleccionada para el artículo, lote y/o propiedades. Sólo lectura

  

Botonera:

  * Confirmar: Guarda la lectura y si es correcta limpia el formulario para recibir la siguiente lectura
  * Finalizar: Nos lleva a la pantalla de lista de lecturas para poder revisarlas

  

![](../../docs_assets/images/hJrNVdrQ8PmInSZ3gKKMSGSkuIZh3ppf1g.png)

  

### Pantalla de Finalización de Regularización

Desde esta pantalla podemos ver las lecturas introducidas, pudiendo eliminar la que queramos. También nos salen los artículos que tienen stock en la ubicación y no se han leído, ya que en caso de regularizar se quedarían a 0.

Botonera:

  * Regularizar: Los artículos leídos se quedarán con el stock informado en la lectura, y los artículos no leídos se quedarán a 0 en dicha ubicación
  * Lecturas: Vuelve a la pantalla de introducción de lecturas, para seguir leyendo artículos de la ubicación
  * Home: Vuelve al menú Principal. Si no hemos regularizado, perderemos las lecturas introducidas para la ubicación

  

![](../../docs_assets/images/tZ_eTAuUUmaIf1OmFb0P6WZat8d6d7ev3Q.png)