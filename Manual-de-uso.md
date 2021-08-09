# Carpetas y archivos

La descarga de los archivos realizada durante la instalación guarda en la carpeta seleccionada los siguientes archivos (entre otros):

1. facturas.py
1. OP.py
1. pdf_merger.py
1. cambio_nombre.py
1. Files/DOCS.xlsx
1. FILES/FBL1N.xlsx

Estos son los necesarios para la utilización del programa y es necesario que no sufran modificaciones.

# Workflow

Esta sección va a servir para ver paso a paso el modo en el que fueron pensados los archivos detallados previamente. El resultado final se traduce en una receta que combina la utilización de los archivos con ayuda del usuario.

## Parametrización de archivos y carpetas

Es necesario completar información en los excel descargados, así como descargar los PDF de las órdenes de pago.

### 1) FILES/OP

* Dentro de la carpeta FILES, crear otra que se llame OP.
* Descargar de SAP todas las ordenes de pago que se vayan a presentar.
* Guardar los archivos pdf en la carpeta FILES/OP con el nombre que baja de SAP por defecto.

### 2) DOCS.xlsx

Completar con los datos del AOPD las columnas del archivo, no modificar los nombres de las columnas.

<table>
<tr>
<td>Nombre columna</td>
<td>Descripción</td>
<td>Valores aceptados</td>
</tr>
<tr>
<td>SOCIEDAD</td>
<td>Código ENARGAS de sociedad Camuzzi</td>
<td>20003, 20004</td>
</tr>
<tr>
<td>SOC</td>
<td>Abreviatura de sociedad Camuzzi</td>
<td>CGS, CGP</td>
</tr>
<tr>
<td>PROYECTO</td>
<td>Código de proyecto</td>
<td>Ej: 20003_2017_04_EQUIPAMIENTOS_0</td>
</tr>
<tr>
<td>OP</td>
<td>Número de orden de pago</td>
<td>Ej: 2000010738, 1900012345</td>
</tr>
<tr>
<td>FECHAOP</td>
<td>Fecha de emisión de orden de pago</td>
<td>Fecha en formato dd/mm/aaaa</td>
</tr>
<tr>
<td>PROVEEDOR</td>
<td>Número de proveedor SAP</td>
<td>Ej: 15997, 15041</td>
</tr>
<tr>
<td>TIPO_DOC</td>
<td>Tipo de documento comercial (Factura, Nota de débito, Nota de crédito)</td>
<td>FC, ND, NC</td>
</tr>
<tr>
<td>NRO_DOC</td>
<td>Número de documento comercial</td>
<td>Alfanumérico con formato 4444A88888888 o 55555A88888888</td>
</tr>
</table>

En el archivo descargado se incluyen tres lineas de ejemplo.

### 3) FBL1N.xlsx




