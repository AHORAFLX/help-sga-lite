# SGA Lite - Novedades

En este artículo se detallarán las novedades y correcciones de cada versión.

  

Notas a tener en cuenta:

  

Para saber cómo actualizar la versión, puedes consultar los siguientes artículos:

  

.-[SGA Lite - Actualización](../SGA%20Lite%20-%20Entorno%20y%20configuración/SGA%20Lite%20-%20Actualización.md)

.-[SGA Lite - Actualización (detalle técnico)](../SGA%20Lite%20-%20Entorno%20y%20configuración/SGA%20Lite%20-%20Actualización%20(detalle%20técnico).md)

  
VERSIONES4.19.0.4

Cuestiones resueltas:
  * Corregido scriptjob que daba error al aplicarlo en una versión 4.4.2400 por la inexistencia de un procedimiento almacenado usado en el mismo.

  

4. 19.0.3

Cuestiones resueltas:

  

  * Desde las recepciones de proveedor si tenemos chequeada la opción "Seleccionar ubicación", cuando estamos leyendo números de serie y pulsamos "Mas series", no se estaba heredando la ubicación.

  

4. 19.0.2

Cuestiones resueltas:

  

  * Se corrige el asistente de recepciones para visualizar el campo Cantidad siempre y evitar los errores al realizar las lecturas.

  

4. 18.0.5

Novedades:

  

  * Se incluye, en las recepciones de pedidos, un nuevo campo para poder introducir la Fecha de Caducidad de los lotes. Esta información se mostrará en el resto de la aplicación (Lecturas de inventarios, regularizaciones, traspasos, consultas de artículos y ubicaciones)

  

4. 18.0.4

Cuestiones Resueltas:

  

  * Se ha actualizado a la versión 8.4.0.13 de Flexygo.

  

  

4. 18.0.3

Cuestiones Resueltas:

  

  * Se utiliza lo moneda de los pedidos de proveedor seleccionados en el asistente de recepciones como moneda del albarán siempre que todos los pedidos tengan la misma moneda. En caso contrario, se sigue utilizando la moneda del proveedor.

  

4. 18.0.2

Cuestiones Resueltas:

  

  * En un asistente de recepción con varios documentos, y sólo un subconjunto de los documentos seleccionados, al crear los albaranes con generación de orden de recepción se producía un error "No pueden existir documentos de distintas series en una misma orden de recepción".

  

4. 18.0.1

Novedades:

  

  * Petición de número de serie y lote en recepciones de proveedor cuando los parámetros de generación automática están a OFF.

  

4. 17.0.0

Novedades:

  

  * Actualización a la versión 8 de Flexygo.

  

4. 16.0.4

Cuestiones resueltas:

  

  * A la hora de trabajar con una base de datos multiempresa, se han realizado los siguientes cambios:
    * Pedidos de cliente: se harán tantos albaranes como series de pedidos distintas tengamos.
    * Pedidos de proveedor: no se permitirá seleccionar pedidos de distintas series.

  

  

4. 16.0.1 

Novedades:

  

  * Se añade funcionalidad para trabajar con números de serie.

  

  

  

4. 14.0.1

Novedades:

  

  * Se añade funcionalidad para realizar [Expediciones de Pedidos de Cliente](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20pedidos%20de%20clientes.md).
  * Se añade funcionalidad para realizar Recepciones de Pedidos de proveedor seleccionando la ubicación por línea.
  * Se añade funcionalidad para poder visualizar el número de lote del proveedor.
  * Se añade funcionalidad para poder realizar traspasos, entradas y salidas manuales en las [consultas de ubicación](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consulta%20de%20ubicaciones.md) y [artículos](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consulta%20de%20artículos.md).

  

  

4. 13.0.1

Novedades:

  

  * Se añade la funcionalidad de impresión de [albaranes ](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20clientes.md)y de [albaranes de envío](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20Albaranes%20de%20envío.md).
  * Se añade la configuración de impresoras:
    * [Actualizar impresoras](../SGA%20Lite%20-%20Entorno%20y%20configuración/SGA%20Lite%20-%20Configuración.md)
    * [Asociar impresoras a albaranes de cliente](../SGA%20Lite%20-%20Entorno%20y%20configuración/SGA%20Lite%20-%20Configuración.md)
    * [Asociar impresoras a albaranes de envío](../SGA%20Lite%20-%20Entorno%20y%20configuración/SGA%20Lite%20-%20Configuración.md)

  

  * Se añade la opción de [asociar códigos de barras](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Asociar%20Códigos%20de%20Barras.md).
  * Se añade la opción de [asociar Dun14](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Asociar%20Dun14.md).
  * Se añade la opción de [consultar códigos de barras](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consultar%20Códigos%20de%20barras.md).
  * Se añade un [histórico de lecturas de los empleados](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Histórico%20de%20lecturas.md).

  

  

  

  

4. 12.0.8

Cuestiones resueltas:

  

  * Se ha modificado el borrado de los asistentes para que no modifique el estado de la orden de carga asociada al mismo.

  

  

  

  

4. 12.0.7

Novedades:

  

  * Se modifica la selección manual de las propiedades para que solo aparezcan en el desplegable las asociadas al artículo seleccionado.

  

  

  

Cuestiones resueltas:

  

  * Se ha modificado la actualización para que se guarden correctamente las personalizaciones en la bbdd "_IC_".

  

  

  

  

4. 12.0.4  

Cuestiones resueltas:

  

  * Se modifica la vista de los asistentes de recepciones para que solo aparezcan los del terminal correspondiente.
  * Se modifica la lectura de código de barras de un lote desde las expediciones para coger el lote correcto.

  

  

  

  

4. 12.0.3

Cuestiones resueltas:

  

  * Se modifica la lectura del código de barras para que también busque el lote del proveedor.

  

  

  

  

  

4. 12.0.1

Novedades:

[_Expediciones de Albaranes de Envíos:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20Albaranes%20de%20envío.md) Salidas de mercancía desde órdenes de carga generadas con albaranes de envío del tipo "Envío a almacén", "Envío a cliente", "Envío a Proveedor" y "Envío por Traspaso". De esta forma se cubren los procesos logísticos no asociados a transacciones comerciales, como por ejemplo un deposito a cliente o un envío a proveedor para un proceso externo de transformación.

  


[_Lectura de Expediciones de Clientes libre:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20clientes.md) el operario podrá realizar la lectura de las expediciones de forma ordenada, como hasta ahora, o bien marcar el check "libre" para poder realizar las lecturas libres de códigos de barras, agilizando de este modo el proceso de carga a los usuarios que no quieran trabajar de forma guiada por el sistema.

  

  

  

Compatibilidad : el SGA Lite es compatible a partir de la versión 4.4.2400.76 deAhora ERP. 

No obstante, a partir de la 4.4.2400.36, versión publicada el 31 de marzo de 2022, habría posibilidad de desplegarlo, en cuyo caso se tendría que comunicar a Fábrica para poder revisar los cambios de Ahora ERP que puedan afectar.

  

  

Cuestiones resueltas:

  

  * Se modifica la generación de albaranes desde las expediciones para que tenga en cuenta que pueden existir varias líneas con el mismo artículo y diferente lote.