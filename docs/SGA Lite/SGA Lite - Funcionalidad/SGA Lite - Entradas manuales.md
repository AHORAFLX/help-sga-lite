# SGA Lite - Entradas manuales

## Entradas manuales

  

### Objetivo

Realizar una entrada rápida de un artículo en almacén, aumentando así su stock en la cantidad introducida.

  

Notas a tener en cuenta:

  * Todos los artículos leídos entrarán en el almacén con el que hemos entrado en la aplicación

  

### Pantalla Entradas

Introducción de los datos del artículo.

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras de ubicación: (Con Multiubicación visible) código de barras de la ubicación donde vamos a realizar la entrada
  * Ubicación: (Con multiubicación visible) Lista de ubicaciones, saldrá la ubicación valor de código leído en el campo anterior o podemos seleccionarla. Obligado
  * Lectura Código de Barras: Código de Barras del artículo
  * Artículo: Lista de artículos, saldrá el artículo leído en el campo anterior o podemos seleccionarlo. Obligatorio
  * Lote: (Artículo con lote. Visible) seleccionaremos el lote que estamos entrando, podemos crear uno nuevo. Obligado
  * Número de serie: (Artículo con Número de serie. Visible) seleccionaremos el número que estamos entrando, podemos crear uno nuevo. Obligado
  * Color (Propiedad P1): (Artículo con Propiedad P1 definida. Visible), Lista de colores. Se rellenará si el código de barras tiene información de P1, sino se selecciona por el usuario. Obligatorio.
  * Talla (PropiedadP2): (Artículo con Propiedad P2 definida. Visible), Lista de Tallas. Se rellenará si el código de barras tiene información de P2, sino se selecciona por el usuario. Obligatorio.
  * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1, si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
  * Stock Ubicación: Indica el stock en la ubicación seleccionada para el articulo,lote y/o propiedades.Sólo lectura
  * Stock: Indica el stock en el almacén para el articulo,lote y/o propiedades.Sólo lectura

  

Botonera:

  * Confirmar: Crea un movimiento de entrada en el almacén para el artículo leído sumando al stock la cantidad introducida
  * Home: Nos lleva al menú principal

  

![](../../docs_assets/images/EG8e8Ez_4YNhOLis36wz_ST-1_Ef6IPFhQ.png)