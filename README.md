# Workshop2 

## Configuracion inicial de Git.

1. Lo primero que haremos sera configurar git con nuestro nombre de usuario y correo y configurar el editor para mensajes de commits.


```bash
git config --global user.name "YunMartTi"
git config --global user.email "martinezjunior.9095@gmai.com"
```

![Configuracion de nombre de usuario y correo de git.](images/01-configuracion-git.png)

```bash

git config --global core.editor \
"\"C:\Program Files\Notepad++\notepad++.exe\" -multiInst -notabbar -nosession"
```
2. Preparacion de directorio de sitio web
```bash
mkdir -p sites
```

## Preparacion del entorno Vagrant.
1. Editar el archivo Vagrant con "code Vagrantfile" para la poder usar la carpeta compartida sites, para ello agregamos las siguiente lineas.

```bash
config.vm.synced_folder "sites/", "/vagrant/sites", owner: "www-data", group: "www-data"
config.vm.synced_folder "sites/", "/home/vagrant/sites"
```
## Clonacion del sitio de ejemplo
Ahora clonamos el repositorio de pruebas dentro de la carpet sites que creamos y configuramos anteriormente.

`git clone https://github.com/mismatso/lospatitos.git lospatitos.com`

Validamos que la que el repositorio se haya clonado correctamete con el comando `ls` y asi fue.

## Configuracion del archivo hosts
Abrimos el archivos hosts desde la terminal con notepad y agregamos:

`192.168.56.10 lospatitos.com`

## Inicio y acceso a la maquina virtual
Iniciamos y accedemos a la maquina virtual.

`vagrant up`

`vagrant ssh`

![Sitio lospatitos.com en funcionamiento.](images/02-vagrant-up.png)

## Instalacion del servidor LAMP
Actualizamos el indice de paquetes e instalamos el servidor  LAMP (Apache, MariaDB, PHP y otras extensiones comunes).

```bash
sudo apt update
sudo apt install -y \
  apache2 \
  vim vim-nox curl \
  mariadb-server mariadb-client \
  php8.2 libapache2-mod-php8.2 \
  php8.2-curl php8.2-bcmath php8.2-mysql \
  php8.2-xml php8.2-zip php8.2-mbstring php8.2-mcrypt
```
![Instalacion de servidor LAMP.](images/03-lamp-install.png)

## Configuracion de Apache
1. Habilitamos los modulos necesarios para Apache para: permitir la reescritura de URL, habilitar soporte HTTPS y facilitar el manejo de hosts virtuales.

`sudo a2enmod rewrite ssl vhost_alias`

2. Configuramos el nombre del servidor en Apache, para ello creamos una configuracion basica que evita advertencias relacionadas con ServerName.

```bash
echo "ServerName localhost" | sudo tee /etc/apache2/conf-available/servername.conf
sudo a2enconf servername.conf
```
![Configuracion de Apache.](images/04-configuracion-Apache.png)

### Publicacion del sitio de ejemplo en Apache
Copiamos el archivo de configuracion incluido en el repositorio hacia el directorio de sitios disponible en Apache y luego habilitamos  el sitio.

`sudo cp /vagrant/sites/lospatitos.com/lospatitos.com.conf /etc/apache2/sites-available/`

`sudo a2ensite lospatitos.com.conf`

Verificamos la configuracion de Apache.

`sudo apache2ctl configtest`

La configuracion fue exitosa (Syntax Ok) entonces procedemos a reiniciar el servicio.

`sudo systemctl restart apache2`

## Restauracion del backup de la base de datos.

`sudo mysql < /vagrant/sites/lospatitos.com/database.sql`

Para verificar que la base de datos se haya creado exitosamente, ingresamos al cliente de MariaDB.

`mysql lospatitos -u lospatitos_app --password=L0sPat1t0sApp!`

Una vez dentro del cliente, ejecutamos el siguiente comando para mostrar las tablas de la base de datos, en nuestro caso, todo  se encuentra bien.

`SHOW TABLES;`

## Verificacion de funcionamiento

Todo funciono de forma correcta.

![Sitio lospatitos.com en funcionamiento.](images/lospatitos-funcionando.png)

## Problemas que se me presentaron.
Al verificar el funcionamiento del sitio web, me di cuenta que Apache seguia cargando su pagina por defecto en el navegador.

### Solucion
Se deshabilito el sitio por defecto con el siguiente comando

`sudo a2dissite 000-default.conf`

# Despliegue del segundo sitio web ---------------------

- A nuestro segundo sitio web le asignamos el siguiente nombre de dominio:

  * misitio.local

- El mismo, fue creado en la siguiente ruta:

  * /ISW811/VMs/webserver/sites/misitio.local

- La estructura de los archivos del sitio es la siguiente:

![Estructura de archivos del sitio.](images/misitio-estructura-archivos.png)

- En el archivo index.php agregamos lo siguiente:
```bash
    
```
- Configuramos nuestro archivo .cof de la siguiente manera.

  `sudo nano /etc/apache2/sites-available/misitio.local.conf`

```bash
<VirtualHost *:80>
        ServerName lospatitos.com
        ServerAlias www.lospatitos.com

        ServerAdmin webmaster@localhost
        DocumentRoot /vagrant/sites/lospatitos.com
        DirectoryIndex index.php index.html

        <Directory /vagrant/sites/lospatitos.com>
                Options FollowSymLinks
                AllowOverride All
                Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/lospatitos_error.log
        CustomLog ${APACHE_LOG_DIR}/lospatitos_access.log combined
</VirtualHost>  
```
![Archivo .conf utilizado para Apache.](images/misitio-creacion-conf.png)

- En el archivo hosts agregamos lo siguiente:
  192.168.56.10 misitio.local

- Ahora habilitamos el sitio y verificamos que la configuración este correcta para posteriormente, reiniciar el servidor.

  `sudo a2ensite misitio.local.conf`

  `sudo apache2ctl configtest`

  ![Habilitar sitio y verificar configuracion de Apache.](images/habilitar-verificar-misitio.png)

  `sudo systemctl restart apache2`

- Captura del navegador mostrando el segundo sitio funcionando.

  ![Segundo sitio web de prueba funcionando](images/misitio-funcionando.png)

## Evidencias mínimas obligatorias
### El entregable deberá demostrar claramente que el estudiante logró:

Configurar Git correctamente.
Crear y compartir el directorio sites con Vagrant.
Clonar el repositorio del sitio lospatitos.com.
Instalar Apache, MariaDB/MySQL y PHP.
Habilitar los módulos requeridos de Apache.
Configurar y habilitar el virtual host de lospatitos.com.
Acceder correctamente a http://lospatitos.com.
Crear un segundo sitio web.
Configurar un segundo virtual host.
Acceder correctamente al segundo sitio desde el navegador.
Documentar todo el proceso en Markdown.
Convertir el documento Markdown a PDF.
Incluir el repositorio Git del trabajo realizado.