# Introducción

Este archivo te guiará en la instalación y configuración de todos los servicios necesarios para poder hospedar el Sistema de Ventas Legacy junto con su Base de Datos.

Se asume que empezarás a trabajar con una instalación fresca de Fedora Server 21, no debe de tener instaladas aplicaciones adicionales o paquetes de aplicaciones.

Los archivos incluidos con este archivo de ayuda estan organizados exactamente como quedarían organizados en el árbol de directorio de Linux, por ejemplo: si se pide "Copiar el archivo hosts al directorio /etc", encontrarás el archivo en esa misma carpeta del árbol de carpetas para los archivos incluidos, tomando como raíz la carpeta donde se encuentra este archivo readme.

En algunas partes se te pedirá que modifiques archivos que ya existen en la instalación de Fedora, los puedes modificar por medio de un editor externo con WinSCP o bien usar vim:

## Una pequeña guía del uso de VIM

Abrir archivo:
```
vi <archivo>
```
Para entrar en modo de inserción, se debe presionar la letra "I"

Una vez terminada la edición, se necesita presionar la tecla ESC, esto hará que vim entre en un modo para aceptar comandos, para guardar los cambios se debe especificar lo siguiente:
```
:wq!
```
- El simbolo ":" indica que se especificarán comandos
- La letra "w" especifica que la edición debe escribise en el archivo
- La letra "q" especifica que se debe cerrar el editor
- El simbolo "!" indica que los comandos deben ejecutarse inmediatamente

Y presionar la tecla ENTER

Empecemos pues...

# Pre requisitos
- Copiar archivo de hosts a /etc
- Copiar carpeta installers en la carpeta /root
- Instalar dependencias:
```
yum install gcc
yum install perl
yum install mlocate
updatedb
yum install libxml2-devel
yum install curl-devel
```

# Apache
## Extracción de código fuente
```
cd /root/installers
tar xvf httpd-2.0.65.tar
```

## Moverse a carpeta de código fuente
```
cd /root/installers/httpd-2.0.65
```

## Configurar la compilación
```
./configure --enable-so --enable-rewrite
```

## Compilar
```
make
```

## Realizar instalación
```
make install
```

## Configurar APXS
**Nota:** Si instalaste PERL antes de instalar el Apache, la configuración del APXS no debería de ser necesaria.
Modificar el archivo de configuración de APXS
```
/usr/local/apache2/bin/apxs
```

para cambiar la linea:
```
#!/replace/with/path/to/perl/interpreter
```
por:
```
#!/usr/bin/perl -w
```


## Agregar excepción a Firewall
Para que se pueda acceder al servicio HTTPd de manera remoto debe abrirse el puerto 80 a conexiones remotas:
```
firewall-cmd --add-service=http --permanent
```
## Configuración del daemon
- Copiar archivo de configuración httpd.conf y el archivo workers.properties a /usr/local/apache2/conf
- Copiar la carpeta conf.d de configuraciones adicionales a /usr/local/apache2
- Copiar el archivo mod_jk.so a la carpeta /usr/local/apache2/modules
- Copiar controlador de daemon (httpd) a /etc/init.d
- Dar permisos de ejecución al controlador de daemon:
```
chmod +x /etc/init.d/httpd
```
- Copiar la unidad de servicio httpd.service a /etc/systemd/systemd/
- Habilitar el inicio automático del daemon:
```
systemctl enable httpd.service
```

# PostgreSQL
## Instalación de los paquetes RPM
```
rpm -ivh /root/installers/postgresql-libs-8.2.20-1PGDG.f14.x86_64.rpm
rpm -ivh /root/installers/postgresql-8.2.20-1PGDG.f14.x86_64.rpm
rpm -ivh /root/installers/postgresql-server-8.2.20-1PGDG.f14.x86_64.rpm
rpm -ivh /root/installers/postgresql-devel-8.2.20-1PGDG.f14.x86_64.rpm
rpm -ivh /root/installers/uuid-1.6.2-34.fc25.x86_64.rpm
rpm -ivh /root/installers/postgresql-contrib-8.2.20-1PGDG.f14.x86_64.rpm
```
**Nota:** Los paquetes deben ser instalados en ese orden, ya que son dependientes unos de otros.



## Configuración del daemon
- Copiar controlador de daemon (postgresql) a /etc/init.d
- Dar permisos de ejecución
```
chmod +x /etc/init.d/postgresql
```
- Inicializar bases de datos del servicio
```
service postgresql initdb --locale=es_MX
```
- Habilitar el inicio automático del servicio
```
systemctl enable postgresql
```

## Configuración de la instancia

Copiar archivos de configuración a /var/lib/pgsql/data
- pg_hba.conf
- pg_ident.conf
- postgresql.conf

## Agregar excepción a Firewall
Para que se pueda acceder al servicio PostgreSQL de manera remota debe abrirse el puerto 5432 a conexiones remotas:
```
firewall-cmd --add-service=postgresql --permanent
```

# PHP
## Extracción de código fuente
```
cd /root/installers
tar xvf php-5.4.33.tar
```

## Moverse a carpeta de código fuente
```
cd /root/installers/php-5.4.33
```

## Configurar la compilación
```
./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pgsql --with-curl --enable-mbstring --enable-soap --enable-zip
```

## Compilar
```
make
```

## Realizar instalación
```
make install
```

## Configuración
Copiar archivo php.ini en /usr/local/lib

# Java / PLJava
## Instalación del paquete RPM
```
rpm -ivh /root/installers/jdk-1_5_0_15-linux-amd64.rpm
```
## Configuración SELinux
Utilizando vi, modificar en el archivo
```
/etc/sysconfig/selinux
``` 
para cambiar la linea 
```
SELINUX=enforcing
```
a 
```
SELINUX=disabled
```

## Configuración de librerias PLJava
Utilizando vi, en el archivo:
```
/etc/ld.so.conf
```
agregar la linea 
```
/usr/java/jdk1.5.0_15/jre/lib/amd64/server
```
Luego, ejecutar el comando 
```
ldconfig
```
Copiar el archivo
```
pljava.so
```
al directorio
```
/usr/lib64/pgsql
```
Copiar la carpeta pljava al directorio
```
/var/lib/pgsql
```
Copiar el archivo 
```
custom.sh
```
al directorio
```
/etc/profile.d
```
y darle permisos de ejecución
```
chmod +x /etc/profile.d/custom.sh
```
# JBoss
## Instalación
Copiar carpeta
```
jboss-4.2.2.GA
```
al directorio
```
/usr/local
```
Conceder permisos de ejecución a los scripts
```
chmod +x /usr/local/jboss-4.2.2.GA/bin/*.sh
```

## Configuración del daemon
- Copiar controlador de daemon (jboss) a /etc/init.d
- Dar permisos de ejecución
```
chmod +x /etc/init.d/jboss
```
- Habilitar el inicio automático
```
systemctl enable jboss
```

# Sistema de Ventas
## Archivos PHP
Copiar archivos del sistema al directorio
```
/var/www/html
```
Reiniciar el servidor
```
shutdown -r now
```
## Base de Datos
Entrar a consola
```
psql -U <usuario>
```
**Nota:** Con la opción -U generalmente se utiliza el usuario postgres, ya sea para la consola, el dump o el restore.

Crear usuario
```
CREATE USER "baja-ferries" PASSWORD 'baja-ferries';
```
Crear Base de Datos
```
CREATE DATABASE agencia ENCODING='LATIN1' OWNER="baja-ferries";
```
Salir de consola de Postgres
```
\q
```
Restaurar esquema
```
pg_restore -U postgres -d <db> -Fc -s -v <archivo>
```
Restaurar datos
```
pg_restore -U postgres -d <db> -Fc -a -v --disable-triggers <archivo>
```
Opciones de pg_restore
```
-U                      Usuario de conexión
-d                      Base de Datos
-Fc                     Formato "custom"
-s                      Solo esquema
-a                      Solo datos
-v                      Verbose
-t                      Tabla
--disable-triggers      Deshabilita triggers
```

## Reportes JBoss
De ser necesario, actualizar reportes y subreportes de JBoss

Reportes:
```
/usr/local/jboss-4.2.2.GA/server/default/deploy/jboss-web.deployer/ROOT.war/reportes
```
Subreportes:
```
/usr/local/jboss-4.2.2.GA/server/default/deploy/jboss-web.deployer/ROOT.war/WEB-INF/classes
```


# Configuración general del servidor
## Configurar secuencias y triggers

- Copiar archivos de /usr/apps
- Ejecutar configurador:
```
cd /usr/apps
php configura_servidor.php <servidor>
```
\<servidor> se refiere al tipo de servidor que se configurará, donde:
```
central: Servidor principal, instalado en el corporativo (consecutivo 0)
pichi o pichilingue: Servidor local de Pichilingue (consecutivo 2)
topo o topolobampo: Servidor local de Topolobampo (consecutivo 3)
maza o mazatlan: Servidor local de Mazatlán (consecutivo 4)
```
# Configuración de Servidor Central

Aqui irá la explicación :P

# Configuración de Servidor Local
Si el servidor fungirá como local se debe configurar la réplica.
## Configurar réplica

- Copiar archivos de /usr/apps
- Dar permisos de ejecución al controlador de daemon:
```
chmod +x /usr/apps/replicacion_start.sh
chmod +x /usr/apps/replicacion_stop.sh
```
- Copiar la unidad de servicio replicacion.service a /etc/systemd/systemd/
- Habilitar el inicio automático del daemon:
```
systemctl enable replicacion.service
```

# Finalizar
Si los pasos se siguieron correctamente, el servidor debe estar completamente instalado y configurado, solo resta reiniciar:
```
shutdown -r now
```

Una vez que reinicie el servidor se debe de poder acceder por medio del navegador al Sistema de Ventas Legacy utilizando como URL la IP del servidor que acabas de instalar y configurar.




