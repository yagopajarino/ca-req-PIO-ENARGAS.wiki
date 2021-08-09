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

Se completa con datos de SAP, utilizando la transacción FBL1N para periodo y proveedores a presentar, e incorporando al layout las siguientes columnas:

1. Acreedor
1. Nro Documento
1. Clase de documento
1. Referencia
1. Fecha de documento
1. Importe en moneda local
1. Moneda local
1. Vencimiento neto
1. Fecha compensación
1. Bloqueo de pago
1. Fe.contabilización
1. División
1. Texto cab.documento
1. Texto
1. Doc.compensación
1. Clave de referencia

La mayor parte de las mismas surgen del layout por defecto, pero verificar que se descargan todas antes de volcar la información al archivo.

Descargada la FBL1N con las columnas detalladas, se pegan los datos descargados al excel FILES/FBL1N.xlsx

## Uso de archivos .py

Luego de seguir los pasos de parametrización de archivos y carpetas, sigue ejecutar los archivos python que automatizan:

* Búsqueda de pdf de documentos comerciales en carpetas del disco compartido.
* Creación de carpetas legajo con ordenes de pago y documentos comerciales en formato pdf.
* Unificación de archivos pdf en uno solo para presentación.
* Renombre de archivos con nomenclatura correspondiente para presentación por SARI.

### _ejecución_ de archivos python

En caso de haber instalado correctamente python en el sistema, los archivos con extensión .py descargados deben figurar con un ícono asi 👉 <img src="https://icon-library.com/images/python-file-icon/python-file-icon-29.jpg" height="25px" width="25px">

Los archivos .py se ejecutan haciendo doble click sobre ellos. Esto abre una pantalla negra y corre las instrucciones indicadas en el archivo, al finalizar se cierra automáticamente.

De ahora en adelante cuando se hable de "ejecutar" un archivo .py se habla de hacer doble click sobre este.

### 4) OP.py

1. Ejecutar el archivo OP.py

Crea un árbol de directorios con el siguiente esquema:

<ul>
<li>Output/</li>
<ul>
    <li>Codigo de proyecto 1/</li>
    <ul>
        <li>Orden de pago 1/</li>
        <ul>
            <li>ordenDePago1.pdf</li>
        </ul>
        <li>Orden de pago 2/</li>
        <ul>
            <li>ordenDePago2.pdf</li>
        </ul>
    </ul>
    <li>Codigo ## de proyecto 2/</li>
    <ul>
        <li>Orden de pago 1/</li>
        <ul>
            <li>ordenDePago1.pdf</li>
        </ul>
        <li>Orden de pago 2/</li>
        <ul>
            <li>ordenDePago2.pdf</li>
        </ul>
    </ul>
</ul>

### 5) facturas.py

1. Ejecutar el archivo facturas.py

Agrega los archivos pdf de documentos comerciales que se encuentran en el disco compartido a las carpetas creadas en el punto 4).

Crea el archivo docs_pdf_sin_asociar.xlsx que detalla los documentos que no tienen pdf asociado.

### 6) pdf_merger.py

Luego de haber completado las carpetas con archivos pdf faltantes (no digitalizados y certificaciones/remitos):

1. Ejecutar el archivo pdf_merger.py

Crea el archivo Binder1.pdf en cada carpeta creada en el punto 4) con la unión de los pdf presentes en la carpeta al momento de la ejecución.

### 7) cambio_nombre.py

1. Ejecutar el archivo cambio_nombre.py
1. Ingresar la ruta a la carpeta dentro de Output a renombrar. Ej: Output\COD_PROY_1

El programa genera la carpeta Output\COD_PROY_1\Renombrados donde se encuentran los archivos unificados con al nomenclatura correspondiente.