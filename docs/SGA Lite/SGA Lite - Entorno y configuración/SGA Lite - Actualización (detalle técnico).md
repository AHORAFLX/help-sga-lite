# SGA Lite - Actualización (detalle técnico)

ACTUALIZACIONES

  

  

Objetivo

  

El objetivo es poder actualizar cualquier tabla, vista, procedimiento almacenado, trigger o función relacionada solamente con el desarrollo de SGA Lite.

Detallaremos a continuación los objetos que se podrían actualizarse automáticamente al bajarnos las versiones.

  

  

Notas a tener en cuenta:

  

No entrarán dentro de estas actualizaciones las modificaciones que son del ERP compartidas con este desarrollo.

No siempre se actualizarán todos los objetos, sólo los que hayan sido modificados de una versión a otra.

  

  

  

Tablas

  * TempAsis_Almacen_Movimientos

  * TempAsis_PDA_OrdenesCarga_Cabecera

  * TempAsis_Pda_OrdenesCarga_DocsCarga

  * TempAsis_PDA_OrdenesCarga_Lecturas

  * TempAsis_PDA_Recepcion_Cabecera

  * TempAsis_Pda_Recepcion_DocsRecep

  * TempAsis_PDA_Recepcion_Lineas

  * TempAsis_PDA_Recepcion_Lineas_Ubic

  * TempAsis_Regularizaciones_Cabecera

  * TempAsis_Regularizaciones_Cabecera_Tipos

  *   

Vistas

  * V_PAKI_Almacenes_Empleados

  * V_PAKI_Articulos_Expediciones

  * V_PAKI_Articulos_Expediciones_Pendientes

  * V_PAKI_Articulos_Propiedades

  * V_PAKI_Articulos_Stocks

  * V_PAKI_Articulos_Stocks_Todos

  * V_PAKI_Asistente_Expediciones_Lecturas

  * V_PAKI_Asistente_Regularizacion_Movimientos

  * V_PAKI_Asistente_Regularizacion_Ubicaciones_NoLecturas

  * V_PAKI_Asistente_Regularizaciones_Cabecera

  * V_PAKI_Asistentes_Expediciones

  * V_PAKI_DescripP1

  * V_PAKI_DescripP2

  * V_PAKI_Objeto_Articulos

  * V_PAKI_OrdenesCarga_Clientes

  * V_PAKI_OrdenesCarga_Envio_Pendientes

  * V_PAKI_OrdenesCarga_Pendientes

  * V_PAKI_Terminales_Empleados

  * VAH_PDA_Asistente_Recepcion_Lecturas

  * VPaKI_Asistente_Expediciones_Albaranes_Envio_Pendientes

  * VPAKI_Inventarios_Lecturas

  * VPDA_Asistente_Recepcion_Pedidos_Pendientes

  * VPDA_Ordenes_Recepcion_Proveedor_Pendientes

  * VPDA_TEmpAsis_Articulos_Existentes_Recepcion

  * VPDA_TEmpAsis_Articulos_NoExistentes_Recepcion

  *   

Funciones

  * Fun_IL_Articulo_Existe_Propiedad

  * Fun_IL_ConfiguracionAlmacen

  * Fun_IL_DameArticulo_Propiedades

  * Fun_IL_Get_Params_SP_FLEXY

  * Fun_IL_PAKI_Comprueba_CodBarras_Expediciones

  * Fun_IL_PAKI_Comprueba_CodBarras_Expediciones_Libre

  * Fun_IL_PAKI_Descrip_Recoger

  *   

Procedimientos Almacenados

  * P_PAKI_RecompilaTodo

  * P_XML_Insert_State_FLEXY

  * pAH_PDA_Recepcion_Elimina_Lectura

  * pAH_PDA_Recepcion_Seleccionar_Pedidos

  * pAH_TemAsis_PDA_Recepciones_Cabecera_Insert

  * pAH_TemAsis_PDA_Recepciones_Lineas_Insert

  * PAKI_PDA_TempAsis_Movimientos_Almacen_Insertar

  * PAKI_PDA_TempAsis_OrdenesCarga_Cabecera_Crear

  * PAKI_PDA_TempAsis_OrdenesCarga_Cabecera_Insertar

  * PAKI_PDA_TempAsis_OrdenesCarga_Lecturas_Eliminar

  * PAKI_PDA_TempAsis_OrdenesCarga_Lecturas_Libre_Insert

  * PAKI_PDA_TempAsis_OrdenesCarga_Lecturas_Update

  * PAKI_TempAsis_Regularizaciones_Cabecera_Insertar

  * PDA_Asistente_Recepcion

  * PDA_Asistente_Recepcion_Cabecera_Crear

  * PDA_Asistente_Recepcion_Lecturas

  * PDA_Asistente_Recepcion_Lineas_Agregar

  * PDA_Asistente_Recepcion_Lineas_Borrar

  * pPAKI_Asistente_Expediciones_Generar_Albaran

  * pPAKI_Asistente_Expediciones_Lecturas_Cambia_Orden

  * pPAKI_Expedicion_Seleccionar_Objeto

  * pPAKI_Expediciones_Busca_Lectura_Barras

  * pPAKI_Inventario_Lecturas_Eliminar

  * pPAKI_Inventarios_Lecturas_Insertar

  * pPAKI_Movimientos_Manuales_Eliminar

  * pPAKI_Movimientos_Manuales_Insertar

  * pPAKI_PDA_TempAssi_Traspaso_Completo

  * pSGA_PDA_Sesion_Check

  * PTest_PAKI_Carga_Documentos