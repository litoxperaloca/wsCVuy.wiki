Aquí explicaremos como ejecutar el código para extraer los datos del CVuy a la base de datos local MYSQL.


### - Edita las variables de configuración del sistema:

Edita el archivo: configSystemVariables.php y setea las variables de conexión a la BD Mysql. Si lo deseas puedes cambiar los valores de php.ini que se setean en este archivo (no recomendado).


### - Edita las variables de configuración de la conexión con la ANII:

Edita el archivo: configANII.php y setea las variables de conexión otorgadas previamente por la ANII para acceder al webservice.


### - Trae la lista de CVs disponibles para descargar

En el navegador, ejecuta:
**http://localhost/wscvuy/getListaInvestigadores.php?action=armarLista**


### - Descarga y parsea a cada tabla de la BD Mysql los CVs de la lista cargada previamente

En el navegador, ejecuta:
**http://localhost/wscvuy/getListaInvestigadores.php?action=traerCVs**
