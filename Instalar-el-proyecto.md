Este proyecto debe instalarse en un directorio ejecutable por apache2
En este ejemplo, vamos a explicar como ejecutarlo en "/var/www/html/" y nombrando al directorio del proyecto "wscvuy"

### - Clonar el proyecto

cd: /var/www/html/

sudo git clone https://github.com/litoxperaloca/wsCVuy.git wscvuy

### - Crear la base de datos e importar estructura del proyecto para llenarla luego con los datos de la ANII

shell>  mysql -h host -u user -p

mysql> CREATE DATABASE wscvuy;

mysql> USE wscvuy;

mysql> SOURCE /var/www/html/wscvuy/BD/initialBD.sql;

### - Crear directorios para la creación de planillas csv y también para archivos txt para analizar con el software iramuteq

mkdir /var/www/html/wscvuy/planillas

mkdir /var/www/html/wscvuy/iramuteq

chmod -R 0777 /var/www/html/wscvuy/planillas

chmod -R 0777 /var/www/html/wscvuy/iramuteq

chmod -R 0777 /var/www/html/wscvuy/dimensionsFiles
