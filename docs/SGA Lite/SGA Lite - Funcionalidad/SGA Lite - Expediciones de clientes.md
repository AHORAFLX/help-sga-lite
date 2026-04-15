# SGA Lite - Expediciones de clientes

## Expediciones de clientesObjetivo

  

El objetivo es poder recopilar la mercancía del almacén que hay que servir al/los cliente/s de una orden de carga, para su salida de almacén, generando al finalizar el/los albarán/es.

  

Notas a tener en cuenta:

  * Es necesario tener al menos una orden de carga en el almacén con el que hemos entrado en la aplicación.
  * Todos los artículos solicitados serán del almacén con el que hemos entrado.
  * Las lecturas introducidas en un asistente de expediciones no tienen ningún efecto sobre el ERP, sólo tendrán efecto al generar los albaranes cuando hayamos concluido las lecturas.

  

### Pantalla de Expediciones

En esta pantalla estarán todas las expediciones inacabadas por terminal. Sólo saldrán los asistentes de expedición de la terminal con la que hemos entrado. 

Para dar de alta una nueva podemos pulsar el botón "Nuevo Asistente".

En cada asistente tenemos 4 Botones:

  * Continuar: Nos abrirá la pantalla de lecturas para que sigamos leyendo los artículos.
  * Ordenar: Nos lleva a una pantalla para ordenar la recogida de artículos.
  * Lecturas(x/y): Nos lleva a la pantalla de lecturas. Entre paréntesis nos indica cuantas lecturas llevamos, sobre las que se solicita recoger.
  * Borrar: Elimina el asistente de expedición y todas las lecturas que hayamos realizado.

  

![](../../docs_assets/images/moruz90PIRTtOUTOOmFy64tl86IzWE4g9w.png)

  

  

### Pantalla de Asistente de Expedición

Esta pantalla sirve para crear un nuevo asistente de expedición. Al guardar el asistente, si tenemos multiubicación, buscará ubicaciones donde hay stock de los artículos a expedir en el almacén de la orden, para indicarnos dónde recogerlos. En el caso que tengamos lotes asignará automáticamente los lotes con stock suficiente para recoger.

Puede pasar que no haya suficiente stock para expedir. En ese caso, no asignará ni ubicaciones ni lotes (en el caso que trabajemos con multiubicación y con lotes).

Los campos que aparecen son los siguientes:

  * Orden de Carga: Lista con las órdenes de carga con pedidos pendientes de expedir en el almacén en que estamos logueados. Obligatorio.
  * Cliente: Lista desplegable con los clientes que tienen pedidos pendientes dentro de la orden de carga seleccionada. No es obligatorio. En caso de no seleccionar cliente, cuando se genere el albarán el programa irá repartiendo los artículos recogidos del almacén sobre todos los pedidos pendientes asociados a la orden.
  * Fecha Albarán: Fecha del/los albarán/es, por defecto sale la del día. Obligatorio
  * Código Ubicación: (Con multiubicación visible). Código de barras de la ubicación destino de la mercancía al recogerla del almacén. No es obligatorio.
  * Ubicación de Recepción: (Con multiubicación visible). Lista con ubicaciones. Por defecto sale la ubicación informada en la orden de carga, a no ser que se haya leído un código de barras en el campo anterior.
  * Actualizar Albarán: Activado: Al generar los albaranes de la orden asociados a las lecturas se actualizarán automáticamente, dando así salida del almacén al stock de los artículos leídos.
  * Libre:
    * Activado: el programa buscará stocks en el almacén y no se indicará al usuario lo que tiene que recoger, sino que irá recogiendo la mercancía por el almacén en función del orden que quiera seguir, siempre que coincida con la mercancía y cantidad que se espera.
    * Desactivado: el programa buscará stocks en el almacén y se indicará al usuario lo que tiene que recoger y dónde.

  

![](../../docs_assets/images/JJJssiHzDjIwD696y5hFTRbf-Nyr4gKMaQ.png)

  

### Pantalla de ordenación lecturas

Desde aquí podemos ordenar las lecturas, o ver el orden en que nos va a pedir los artículos para recoger. En cada artículo podemos ver una flecha hacia arriba y otra hacia abajo para poder cambiar la posición de los mismos.

Desde esta pantalla también podemos iniciar las lecturas de los artículos de salida pulsando sobre el botón "Lecturas".

  

![](../../docs_assets/images/dsIAw3a5PoHwW7jMwdbrlJA8WvXO1NRuDw.png)  

  

### Pantalla de Lecturas

En esta pantalla nos saldrá el siguiente artículo a recoger indicando: el artículo que debemos recoger, el lote (si lleva lotes), las propiedades a recoger (si tiene propiedades), la ubicación donde dirigirnos (Si tenemos multiubicación) y la cantidad.

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras de ubicación: (Con multiubicación visible). Código de barras de la ubicación donde vamos a recoger el artículo. No es obligatorio.
  * Ubicación: (Con multiubicación visible). Lista desplegable de ubicaciones. Por defecto saldrá puesta la ubicación dónde tenemos que recoger el artículo, o la leída en el campo anterior. Obligatorio.
  * Lectura Código de Barras: Lectura del código de barras del artículo. El código de barras debe pertenecer al artículo que se espera, de lo contrario aparecerá un mensaje.
  * Artículo: Lista Desplegable. Si hemos pasado el código de barras en el campo anterior este campo saldrá rellenado, sólo permite seleccionar el artículo que se espera y no otro. Obligatorio
  * Lote: (Artículo con Lotes visible.) Lista Desplegable. Por defecto saldrá el lote que se espera, pero podemos cambiarlo. Obligatorio
  * Color (Propiedad P1): (Artículo con propiedad P1 definida visible). Saldrá por defecto la que se espera, no es editable.
  * Talla (PropiedadP2): (Artículo con propiedad P2 definida visible). Saldrá por defecto la que se espera, no es editable.
  * Número de Serie: (Artículo con Número de Serie visible). Lista Desplegable. Lista de números de serie para el artículo seleccionado almacén y ubicación. Obligatorio.
  * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1 , si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
  * Cantidad: Cantidad de artículo que recogemos, en ningún caso podrá ser mayor de la esperada. Obligatorio.

Botonera:

  * Confirmar: Guarda la lectura y si es correcta limpia el formulario para recibir la siguiente lectura
  * Finalizar: Nos lleva a la pantalla de lecturas para poder revisarlas y generar los albaranes
  * Siguiente: Va a la pantalla de lectura del siguiente artículo a recoger
  * Cod. Barras: Nos pide un código de barras, si encuentra este artículo refresca la pantalla de lecturas para este artículo en lugar del que estaba preparado para leer

  

![](../../docs_assets/images/-DacqxRvYvQZlh-1HRRtee1jHrV3YXaNkw.png)

  

### Pantalla de Finalización de Expedición

Desde esta pantalla podemos eliminar una o todas las lecturas y generar albaranes

Botonera:

  

  * Albarán: Llama al proceso que casa las lecturas con las líneas de la orden de carga pendientes, una vez marcadas para albarán las líneas de pedido recogidas se generarán uno o varios albaranes de cliente y se actualizarán dependiendo de si hemos solicitado la actualización o no. Una vez finalizado si todo va bien, se eliminará este asistente y se mostrará una nueva página con el o los albaranes generados. En esta página se mostrará:
    * Lista de albaranes con el número de albarán, el cliente, el año, el número de series y la fecha.
    * Botonera:
      * Imprimir: Manda a imprimir el albarán seleccionado a la impresora asociada a la terminal para el albarán de cliente

  

Eliminar Todas: Elimina todas las lecturas realizadas desde este asistente
  * Lecturas: Vuelve a la pantalla de lecturas, pidiendo el siguiente artículo a recoger, si queda alguno.
  * Home: Vuelve al menú Principal

  

![](../../docs_assets/images/2dGWf4lIvseb3Ml3TFhRGtEpH9NpTEuHtQ.png)

  

![](../../docs_assets/images/DGUa6b-hv0Nd1EPJka6m5JKG1qFCIK0NDw.png)