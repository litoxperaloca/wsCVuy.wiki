Para poder instalar y ejecutar este código, su sistema debe contar con apache2+mysql+php.
Si utiliza debian puede seguir este tutorial: https://www.linuxbabe.com/debian/install-lamp-stack-debian-9-stretch

### - Instalar git para poder clonar el proyecto

**sudo apt-get install git**


### - Servidor de páginas web. Recomendamos apache2.
Instalación en debian:

**sudo apt-get install apache2 apache2-utils**


### - Soporte para CURL para poder descargar desde la ANII
Instalación en debian:

**sudo apt-get install curl**


### - Base de datos MYSQL
Instalación en debian:

**sudo apt-get install mysql-server mysql-client**
**sudo mysql_secure_installation**


### - Soporte PHP7 + extensiones (incluída curl)
Instalación en debian:

**sudo apt-get install php7.0 libapache2-mod-php7.0 php7.0-mysql php-common php7.0-cli php7.0-common php7.0-json php7.0-opcache php7.0-readline php-curl**
