Este proyecto implementa un sistema de automatización para la gestión de solicitudes de cotización (RFQs) utilizando n8n,
 integrando Outlook, Airtable y Excel/SharePoint.
El objetivo es reducir el trabajo manual, asegurar la trazabilidad de cada solicitud y garantizar que ninguna cotización 
se pierda aunque falle la integración.

El sistema se compone de un workflow principal y varios workflows secundarios:

Workflow Principal – RFQ Automation  
Orquesta la recepción, validación y registro de RFQs desde múltiples fuentes.

AirTable to Control  
Sincroniza registros modificados en Airtable con la hoja de control en Excel.

Exell Lines  
Inserta nuevas cotizaciones en la tabla de Excel cuando son recibidas desde otro workflow.

Outlook Trigger  
Procesa correos electrónicos entrantes y los envía al flujo de múltiples RFQs.

Funcionamiento General
Recepción de datos

Correos electrónicos en Outlook.

Registros modificados en Airtable.

Datos JSON recibidos desde otros workflows.

Validación y filtrado

Se descartan correos internos.

Se comparan fechas de creación/modificación para evitar duplicados.

Procesamiento en lotes

Los correos con múltiples RFQs se dividen en lotes.

Los datos se transforman y estandarizan.

Registro en Excel/SharePoint

Actualización de registros existentes mediante el campo CN.

Inserción de nuevas filas en la tabla TABLA.

Gestión de errores

En caso de fallo, se envía un correo automático a quien convenga con los datos de la solicitud para ingreso manual.

