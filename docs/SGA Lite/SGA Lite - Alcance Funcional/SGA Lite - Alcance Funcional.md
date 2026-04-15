# SGA Lite - Alcance Funcional

## P RACTICALITY, A GILITY,K NOWLEDGE, I NTELLIGENCE

####   

### Ámbito de la aplicación

P.A.K.I. es un software para almacenes cuya gestión es sencilla. Su ámbito de aplicación es el siguiente:

  

  * Almacenes: Para empresas con uno o más almacenes.
  * Ubicaciones: Para empresas donde los almacenes pueden tener más de una ubicación,
  * Lotes: Para empresas donde sus artículos pueden llevar lotes.
  * Propiedades: Para empresas donde sus artículos pueden llevar hasta dos propiedades.
  * Localizaciones: Para empresas que tienen localizaciones por artículo y almacén.
  * Números de serie: Para empresas donde sus artículos pueden llevar números de serie.

  

No se contempla en este Software:

  * Doble unidad: No se gestionan artículos con más de una unidad de medida.
  * Más de dos propiedades: No se gestionan artículos con más de dos propiedades.
  * Gestión de Bultos: No gestionan bultos.

  

  

### Funcionalidad


Resumen de los puntos que se contemplan:

  * [_Recepciones de Proveedor:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Recepciones%20de%20proveedor.md) Entradas de mercancía desde órdenes de recepción o pedidos pendientes de proveedor.
  * [_Expediciones de Cliente:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20clientes.md)_ Salidas de mercancía desde órdenes de carga para generar albaranes a clientes.
  * [_Expediciones de Albaranes de Envíos:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20Albaranes%20de%20envío.md)_ : Salidas de mercancia desde órdenes de carga generadas con albaranes de envío del tipo "Envío a almacén", "Envío a cliente", "Envío a Proveedor", "Envío por Traspaso".
  * [_Expediciones de Pedidos de Clientes:_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Expediciones%20de%20pedidos%20de%20clientes.md)_ : Salidas de mercancia desde pedidos de clientes sin necesidad de crear órdenes de carga.
  * Regularizaciones: Entradas y salidas de artículos de almacén con distintos instrumentos, inventarios, regularizaciones, traspasos.
    * [_Inventarios_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Inventarios.md)_
    * [_Regularización ubicaciones_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Regularización%20de%20Ubicaciones.md)
    * [_Entradas Manuales_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Entradas%20manuales.md)
    * [_Salidas Manuales_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Salidas%20Manuales.md)
    * [_Traspasos_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Traspasos.md)

  

  * Utilidades. Para buscar artículos de almacén o contenidos de ubicaciones:
    * [_Consulta de Artículos_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consulta%20de%20artículos.md)
    * [_Consulta de Ubicaciones_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consulta%20de%20ubicaciones.md)
    * [_Asociar Códigos de Barras_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Asociar%20Códigos%20de%20Barras.md)
    * [_Asociar Dun14_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Asociar%20Dun14.md)
    * [_Consultar Códigos de Barras_](../SGA%20Lite%20-%20Funcionalidad/SGA%20Lite%20-%20Consultar%20Códigos%20de%20barras.md)
  *  _Configuración_. Asociar empleados a almacenes y terminales. Además hay disponible una opción de cargar datos demo para poder realizar pruebas.
  * _Cambio de almacén_: Permite al usuario cambiarse de almacén, terminal o máquina sin salir del programa.

  

![](../../docs_assets/images/KjCyOFwluy2EJZ69p3qcFo88OAfV4NuBtA.png)

  

### 

### Personalizaciones

Este software está pensado para ser una guía de programación de una PDA con flexygo, permitiendo su personalización.

Desde aquí podrás conocer las [_consideraciones sobre las personalizaciones._](SGA%20Lite%20-%20Consideraciones%20sobre%20personalizaciones.md)