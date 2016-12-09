# Bienvenidos a la wiki del generador-gml 
**generador-gml** es un script AutoLISP para la generación de ficheros GML INSPIRE de parcela catastral y de edificio.
Este complemento permite exportar desde AutoCAD ficheros en formato GML Inspire de parcela catastral y de edificio. AutoCAD puede tomar como información de partida la cartografía catastral obtenida desde la Sede Electrónica del Catastro (SEC), en formato DXF o DWG. Los ficheros GML INSPIRE de parcela catastral obtenidos podrá ser validados en la Sede Electrónica del Catastro (SEC) para obtener el Informe de Validación Gráfica exigido por notarios y registradores. El generador es  software libre publicado con licencia GPL

# Características.
* Genera tanco **GML de parcela** para las RGA como **GML de edificio** para altas de obra nueva.
* Trabaja **directamente desde AutoCad**, no es necesario exportar s DXF y convertirlo.
* Permite **nombrar las  parcelas**, ya sea con referencias catastrales para parcelas que conservan la referencia o con el nombres de la parcela usado en el protocolo de segregación o re-parcelación.
* Soporta parcelas con "_**islas**_" o diseminados.
* Es compatible con todas las versiones de de AutoCad, con versiones modernas y con **versiones antiguas**  

# Uso.
Para utilizarlo hay que incluir el script en AutoCad desde el menú de _herramientas_.
También hay que ir a las _opciones_ de AutoCad y añadir el directorio donde está el fichero  GML_EDIFICIO.dcl a la lista de directorios: "_Opciones de AutoCad_"-> "_Ruta de búsqueda de archivo de soporte_".
La cartografía de partida hay que descargarla desde la Sede Electrónica del Catastro.
Las polilíneas que definen las parcelas o los perímetros de los edificios han de ser ser convertidas a polilíneas cerradas, para lo cual se recomienda el uso del comando polcont. Mejor ver los videos demostrativos de los ejemplos.

# Ejemplos.
Hay un par de ejemplos de uso en youtube.

# Noticias.
Hay un blog para mantenerse al tanto de todo lo relacionado con el script.
[generador-gml.blogspot.com.es](http://generador-gml.blogspot.com.es/) 

# Contacto.
El correo de contacto es generador-gml (@) gmail .com 