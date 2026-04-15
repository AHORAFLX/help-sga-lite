# SGA Lite - Configuración

## Configuración![](../../docs_assets/images/As3I9yTXLqD84MrsfCEB1Yt7B7Z5LdJ1yA.png)

  

###  Asociar Terminales a Empleados

Objetivo

  

Poder indicar los empleados que usan la aplicación con que terminales pueden trabajar.

  

Notas a tener en cuenta:

  * Los empleados deberán haberse dado de alta en el ERP y en la aplicación
  * Las terminales deberán haberse dado de alta en el ADMON ([en el apartado de Interfaz --> Terminales encontraremos un mantenimiento para crearlos](../SGA%20Lite%20-%20FAQ/SGA%20Lite%20-%20FAQ%20-%20%20¿Cómo%20creo%20los%20terminales-.md)).

  

  

### Pantalla de Terminales Empleados asociados

Nos saldrá una relación de Terminales Empleados asociados, si está vacía es que aún no existe ninguna asociación.

Botones:

  * Filtro: En el caso que queramos filtrar podemos elegir si queremos filtrar por texto o por propiedad
  * Nuevo: Abre una pantalla para relacionar empleados con terminales.

  

![](../../docs_assets/images/CEp9CvczG9JBoYKmedltFZSiiM0LB3QxJQ.png)

  

### Pantalla Relación Terminal-Empleado

Aquí relacionaremos una terminal con un empleado

Campos:

  * Terminal: Lista de terminales del ERP
  * Empleado: Lista de empleados del ERP.

Botones:

  * Guardar: Guarda los datos introducidos
  * Nuevo: Limpia el formulario para una nueva introducción.

  

  

### Asociar Almacenes a Empleados

### Objetivo

Poder indicar los empleados que usan la aplicación en que almacenes de la compañía pueden trabajar

  

Notas a tener en cuenta:

  * Los empleados deberán haberse dado de alta en el ERP y en la aplicación
  * Los almacenes deberán haberse dado de alta en el ERP

  

### Pantalla de Almacenes Empleados asociados

Nos saldrá una relación de Almacenes Empleados asociados, si está vacía es que aún no existe ninguna asociación.

Botones:

  * Filtro: En el caso que queramos filtrar podemos elegir si queremos filtrar por texto o por propiedad
  * Nuevo: Abre una pantalla para relacionar empleados con almacenes.

  

![](../../docs_assets/images/mzz6mDCDdG4OLK2yJckb0swTasatzsL7lQ.png)

  

### Pantalla Relación Almacén-Empleado

Aquí relacionaremos un almacén con un empleado

Campos:

  * Almacén: Lista de almacenes del ERP
  * Empleado: Lista de empleados del ERP.

Botones:

  * Guardar: Guarda los datos introducidos
  * Nuevo: Limpia el formulario para una nueva introducción.

  

  

### Actualizar Impresoras

Busca las impresoras asociadas al equipo. Este botón deberá ejecutarse al menos una vez para que las impresoras asociadas al equipo se guarden. En caso de añadir o eliminar alguna impresora del equipo también debería ejecutarse para mantener el registro de impresoras actualizado.

IMPORTANTE: los reports que se imprimien están dentro de la carpeta de instalación, en _.../custom/reports_ (ejemplo: _C:\inetpub\wwwroot\SGALITE5\custom\Reports_)

_En caso de querer personalizarlos se deberán machacar los estándar._

  

![](../../docs_assets/images/O7N3K9nS4mqRU5nVA4NidzFWDjOfoP3_oQ.png)  

  

### Asociar Impresora a Albaranes de Clientes

Abre una ventana en la que podrá elegirse en un desplegable la impresora que quiera asociarse al terminal para el informe asociado a los albaranes de cliente. En caso de cambiar de impresora deberá volver a ejecutarse.

  

![](../../docs_assets/images/Nw4Ny6Ueb_88emQcHG15gEPTL11jGHL1OA.png)

  

  

### Asociar Impresora a Albaranes de Envío

Abre una ventana en la que podrá elegirse en un desplegable la impresora que quiera asociarse al terminal para el informe asociado a los albaranes de envío. En caso de cambiar de impresora deberá volver a ejecutarse.

  

### Cargar Datos Demo

### Objetivo

Carga la base de datos con datos de prueba para poder realizar pruebas o demostraciones a posibles clientes. Carga almacenes con y sin ubicaciones, además de pedidos de clientes, y proveedores, órdenes de carga, órdenes de recepción e inventarios, en los almacenes "Principal" y "Almacén SGA".

  

Notas a tener en cuenta:

  * Para poder cargar los datos demo, la base de datos deberá estar vacía, de lo contrario, emitirá un mensaje y no los cargará.