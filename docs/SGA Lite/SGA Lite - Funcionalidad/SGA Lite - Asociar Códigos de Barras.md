# SGA Lite - Asociar Códigos de Barras

### Asociar Códigos de barras

  

### Objetivo

  

Poder asociar nuevos códigos de barras a artículos sin propiedades y con propiedades.

Poder desasignar un código de barras de un artículo y reasignarlo a otro elegido en la pantalla.

  

Notas a tener en cuenta:

  * Si a un artículo que ya cuenta con un código de barras se le asigna otro, el código de barras que tenía asignado se eliminará.
  * Para realizar una asignación es necesario que esté relleno el campo código de barras y el campo del artículo. Si el artículo tiene una o ambas propiedades será necesario rellenarlas también.
  * Si asignamos un código de barras a un artículo que ya está asociado a otro artículo distinto, saldrá una nueva venta para solicitar confirmación. En caso de confirmar se asignará el código de barras al nuevo artículo y se eliminará del anterior

  

  

### Pantalla asocia Códigos de Barras

  

Introducción de los datos del artículo.

Los campos que aparecen son los siguientes:

  * Lectura Código de Barras: Código de barras asignado o un nuevo código de barras a asignar. Si el código de barras ya está asignado a un artículo, al introducirlo (el código de barras) se mostrará el artículo al que está asignado y si este tiene propiedades se mostrarán también sus propiedades.
  * Artículo: Saldrá el artículo leído en el campo “Lectura Código de Barras” o podemos seleccionarlo. Obligatorio
  * Color (Propiedad P1): (Artículo con Propiedad P1 definida. Visible), Lista de colores. Se rellenará si el código de barras tiene información de P1, sino se selecciona por el usuario. Para poder asociar un código de barras a un artículo será obligatorio rellenar el campo “Color” en caso de que el artículo cuente con dicha propiedad.
  * Talla (Propiedad P2): (Artículo con Propiedad P2 definida. Visible), Lista de Tallas. Se rellenará si el código de barras tiene información de P2, sino se selecciona por el usuario. Para poder asociar un código de barras a un artículo será obligatorio rellenar el campo “Talla” en caso de que el artículo cuente con dicha propiedad.

  

  

Botonera:

  * Asociar: Asigna el código de barras que se encuentre en sus correspondientes campos con el artículo seleccionado. Si dicho artículo cuenta con un Código de Barras este será desasignado y eliminado, como se explica en líneas anteriores.

  

![](../../docs_assets/images/FX-nKgauA-QF06oeEiT8hbN9JIES5jYmeg.png)