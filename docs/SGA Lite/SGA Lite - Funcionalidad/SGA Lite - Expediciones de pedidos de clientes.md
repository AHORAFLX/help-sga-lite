# SGA Lite - Expediciones de pedidos de clientes

Expediciones de Pedidos de ClienteObjetivo

El objetivo es poder recoger la mercancía de almacén que hay que servir de uno o varios pedidos del mismo cliente, teminando por la generación de un albarán de cliente actualizado o sin actualizar.

  

Notas a tener en cuenta:

  * Todos los pedidos seleccionados deberán tener la misma moneda y cambio.
  * Todos los artículos solicitados serán del almacén con el que hemos entrado.
  * Las lecturas introducidas en un asistente de expediciones no tienen ningún efecto sobre el ERP, sólo tendrán efecto al generar los albaranes cuando hayamos concluido las lecturas.

  

Pantalla de Expediciones de Pedidos de proveedor

En esta pantalla estarán todas las expediciones inacabadas por terminal y almacén de pedidos de cliente. Sólo saldrán los asistentes de expedición de la terminal con la que hemos entrado.

Para dar de alta una nueva podemos pulsar el botón "Nuevo Asistente".

En cada asistente tenemos 4 Botones:

  * Continuar: Nos abrirá la pantalla de lecturas para que sigamos leyendo los artículos a sacar
  * Ordenar: Nos lleva a una pantalla para ordenar la recogida de artículos
  * Lecturas(x/y): Nos lleva a la pantalla de lecturas. Entre paréntesis nos indica cuantas lecturas llevamos, sobre las que se solicita recoger
  * Borrar: Elimina el asistente de expedición y todas las lecturas que hayamos realizado

  

![](../../docs_assets/images/_HZ9-1reV4RQr_ZZxCWfd056nqYS8P05jA.png)

Pantalla de Asistente de Expedición

Esta pantalla sirve para crear un nuevo asistente de expedición. Al guardar el asistente si tenemos multiubicación buscará ubicaciones donde hay stock de los artículos a expedir en el almacén de la orden para indicarnos donde recogerlos. En el caso que tengamos lotes asignará automáticamente los lotes con stock suficiente para recoger.

Puede pasar que no haya stock suficiente stock para expedir, en ese caso no asignará ni ubicaciones ni lotes. En el caso que trabajemos con multiubicación y con lotes.

Los campos que aparecen son los siguientes:

  * Cliente: Lista de clientes con pedidos pendientes de expedir, en el almacén en que estamos logueados. Es obligatorio seleccionar uno.
  * Fecha Albarán: Fecha del/los albarán/es, por defecto sale la del día. Es obligatorio
  * Libre:
    * Activado: el programa no buscará stocks en el almacén y no se indicará al usuario lo que tiene que recoger, el usuario irá recogiendo la mercancía por el almacén a su libre albedrío pero tendrá que coincidir con la mercancía y la cantidad que se espera
    * Desactivado: el programa buscará stocks en el almacén y se indicará al usuario lo que tiene que recoger y dónde

Podemos seleccionar que Pedidos vamos a recoger pulsando el botón "Pedidos", en el cual nos saldrán todos los Pedidos de pendientes del cliente seleccionado, en principio estarán todos seleccionados pero podemos quitar la selección del albarán que queramos.

Desde esta pantalla también podemos iniciar las lecturas de los artículos de salida pulsando sobre el botón "Lecturas"

  

![](../../docs_assets/images/qecB_rOggmVH2H9ar6wwATbA3YzQtjFfig.png)  

  

Pantalla de ordenación lecturas

Desde aquí podemos ordenar las lecturas, o ver el orden en que nos va a pedir los artículos para recoger. En cada artículo podemos ver una flecha hacia arriba para subir dicho artículo de posición y una flecha hacia abajo para bajar dicho artículo de posición

No saldrá la ordenación si hemos elegido las lecturas "libres".

  

![](../../docs_assets/images/LlLOMjHHyEvTsopxtGMTqEITQCPfUl-hlQ.png)

  

  

Pantalla de Lecturas

  * Modo libre  
Nos saldrá una pantalla para ir introduciendo los artículos y las cantidades recogidas, no informará de ningún campo por defecto ya que es el modo "libre"  
Los campos que aparecen son los siguientes:
    * Lectura Código de Barras de ubicación: (Con multiubicación visible). Código de barras de la ubicación donde vamos a recoger el artículo, no es obligado.
    * Ubicación: (Con multiubicación visible). Lista desplegable de ubicaciones. Obligado
    * Lectura Código de Barras: Lectura del código de barras del artículo. El código de barras debe pertenecer a un artículo que se espera en otro caso saldrá un error
    * Artículo: Lista Desplegable. Si hemos pasado el código de barras en el campo anterior este campo saldrá rellenado, sólo permite seleccionar un artículo que se espera y no otro. Obligatorio
    * Lote: (Artículo con Lotes visible.) Lista Desplegable. Lista de lotes con stock para el artículo seleccionado almacén y ubicación. Obligatorio
    * Color (Propiedad P1): (Artículo con propiedad P1 definida visible). Lista de propiedades que se esperan para el artículo, no es editable.
    * Talla (PropiedadP2): (Artículo con propiedad P2 definida visible). Lista de propidades que se esperan para el artículo, no es editable.
    * Número de Serie: (Artículo con Número de Serie visible). Lista Desplegable. Lista de números de serie con stock para el artículo seleccionado almacén y ubicación. Obligatorio.
    * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1 , si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
    * Cantidad: Cantidad de artículo que recogemos, en ningún caso podrá ser mayor de la esperada. Obligatorio.
  * Botonera:
    * Confirmar: Guarda la lectura y si es correcta limpia el formulario para recibir la siguiente lectura
    * Finalizar: Nos lleva a la pantalla de lecturas para poder revisarlas y generar los albaranes
  * Modo No Libre  
En esta pantalla nos saldrá el siguiente artículo a recoger indicando, el artículo que debemos recoger, el lote (si lleva lotes), las propiedades a recoger (si tiene propiedades), la ubicación donde dirigirnos (Si tenemos multiubicación) y la cantidad.  
Los campos que aparecen son los siguientes:
    * Lectura Código de Barras de ubicación: (Con multiubicación visible). Código de barras de la ubicación donde vamos a recoger el artículo, no es obligado.
    * Ubicación: (Con multiubicación visible). Lista desplegable de ubicaciones. Por defecto saldrá puesta la ubicación dónde tenemos que recoger el artículo, o la leída en el campo anterior. Obligado
    * Lectura Código de Barras: Lectura del código de barras del artículo. El código de barras debe pertenecer al artículo que se espera en otro caso saldrá un error
    * Artículo: Lista Desplegable. Si hemos pasado el código de barras en el campo anterior este campo saldrá rellenado, sólo permite seleccionar el artículo que se espera y no otro. Obligatorio
    * Lote: (Artículo con Lotes visible.) Lista Desplegable. Por defecto saldrá el lote que se espera, pero podemos cambiarlo. Obligatorio
    * Color (Propiedad P1): (Artículo con propiedad P1 definida visible). Saldrá por defecto la que se espera, no es editable.
    * Talla (PropiedadP2): (Artículo con propiedad P2 definida visible). Saldrá por defecto la que se espera, no es editable.
    * Número de Serie: (Artículo con Número de Serie visible). Lista Desplegable. Lista de números de serie con stock para el artículo seleccionado almacén y ubicación. Obligatorio.
    * Cajas: Sólo saldrá si en el artículo tenemos definido el campo "cantidad Bulto" >1 , si indicamos el número de cajas, rellenará la cantidad como Cajas*"Cantidad Bulto".
    * Cantidad: Cantidad de artículo que recogemos, en ningún caso podrá ser mayor de la esperada. Obligatorio.
  * Botonera:
    * Confirmar: Guarda la lectura y si es correcta limpia el formulario para recibir la siguiente lectura
    * Finalizar: Nos lleva a la pantalla de lecturas para poder revisarlas y generar los albaranes
    * Siguiente: Va a la pantalla de lectura del siguiente artículo a recoger
    * Cod. Barras: Nos pide un código de barras, si encuentra este artículo refresca la pantalla de lecturas para este artículo en vez del que estaba preparado para leer

  

![](../../docs_assets/images/LS3TMQgQzoOVG8DBGsaR-OX7d2Ysu-r-Aw.png)

  

Pantalla de Finalización de Expedición

  

Desde esta pantalla podemos eliminar una o todas las lecturas y generar albaranes

Botonera:

  * Albarán: Llama al proceso que casa las lecturas con las líneas de la orden de carga pendientes, una vez marcadas para albarán las líneas de pedido recogidas se generarán un albarán de cliente y se actualizarán dependiendo de si hemos solicitado la actualización o no. Una vez finalizado si todo va bien, se eliminará este asistente y se mostrará una nueva página con el o los albarenes generados. En esta página se mostrará:
    * Lista de albaranes con el identificador del albarán, el número de albarán, el almacén de destino y la fecha.

    * Botonera:

      * Imprimir: Manda a imprimir el albarán seleccionado a la impresora asociada a la terminal para el albarán de cliente

  * Eliminar Todas: Elimina todas las lecturas realizadas desde este asistente
  * Lecturas: Vuelve a la pantalla de lecturas, pidiendo el siguiente artículo a recoger, si queda alguno.
  * Home: Vuelve al menú Principal

  

  

![](../../docs_assets/images/BVAR8jT3K_cnk5DOXZCJmWqWm0SlS2AXUw.png)

  

![](../../docs_assets/images/oGUAE61kt6IejojohmOnzabEJbeqt9BOzQ.png)