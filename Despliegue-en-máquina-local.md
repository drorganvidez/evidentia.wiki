# 0. Software necesario
Laravel proporciona una máquina virtual llamada **Homestead**. Para ello, es necesario tener el siguiente software instalado en la máquina donde se quiera desplegar Evidentia:
* [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Descargar Vagrant](https://www.vagrantup.com/downloads.html).
* [Descargar Git (para Windows)](https://git-scm.com/download/win)
* [Descargar Git (para Mac)](https://sourceforge.net/projects/git-osx-installer/files/git-2.6.3-intel-universal-mavericks.dmg/download?use_mirror=autoselect)  

Nota: es necesario reiniciar después de instalar Vagrant.

# 1. Clonar repositorio de Evidentia
`git clone https://github.com/drorganvidez/evidentia.git evidentia`

# 2. Descarga de Laravel Homestead
Vagrant ya tiene configurada su propia máquina virtual (box), la podemos descargar de su repositorio oficial:  

`vagrant box add laravel/homestead`  

Este proceso demora unos minutos, dependiendo de la conexión a internet. Debemos elegir la opción 3, Virtualbox  

# 3. Configuración de Laravel Homestead
Para facilitar la tarea de la configuración de la máquina virtual, Laravel nos proporciona un repositorio con los archivos necesarios:  

`git clone https://github.com/laravel/homestead.git Homestead`  
`cd Homestead`  

Crear archivo `Homestead.yaml` en la carpeta `Homestead` creada mediante el comando anterior con la siguiente información:
```
---
ip: "192.168.10.10"
memory: 2048
cpus: 2
provider: virtualbox

folders:
    - map: RUTA_PROYECTO_EVIDENTIA_CLONADO
      to: /home/vagrant/laravel

sites:
    - map: evidentia.test
      to: /home/vagrant/laravel/public

databases:
    - homestead
```
**Importante**: cambiar **RUTA_PROYECTO_EVIDENTIA_CLONADO** por la ruta correcta donde clonaste el repositorio de Evidentia.  
**Sugerencia**: si la ruta contiene espacios en blanco, se aconseja el entrecomillado " " o puede que Vagrant arroje algún error.

# 4. Puesta en marcha de Vagrant
Desde la carpeta `Homestead`, hacemos:  

`vagrant up`  

Esto leerá el archivo de configuración `Homestead.yaml` y creará una MV con dicha configuración.  
**Se demora bastante la primera vez.**

# 5. Configuración de host virtuales (opcional)
Es posible hacer uso de los host virtuales para el acceso rápido a la aplicación a través del navegador.
## 5.1 Configuración de host en Windows
1. Presione la tecla Windows.
2. Teclee Bloc de Notas (Notepad) en el campo de búsqueda.
3. En los resultados de búsqueda, dé clic derecho en Bloc de notas (Notepad) y elija Ejecutar como administrador (Run as administrator).
4. En Bloc de Notas (Notepad), abra el siguiente archivo:
`c:\Windows\System32\Drivers\etc\hosts`
5. Añada la siguiente línea:
`192.168.10.10  evidentia.test`
6. Elija Archivo > Guardar (File > Save) para guardar sus cambios.

## 5.2 Configuración de host en Mac y Linux
`sudo nano /etc/hosts`      
Añadir la siguiente línea  
`192.168.10.10  evidentia.test`    
Guardar archivo con `Ctrl + O` y cerrar con `Ctrl + X`

# 6. Acceder a Laravel Homestead
Es de suma utilidad poder acceder mediante terminal a la máquina virtual para hacer uso de los comandos propios de Laravel. No en vano, no deja de ser un Ubuntu virtualizado, con la ventaja de poder trabajar desde tu máquina local y no depender de la virtualización de un escritorio consumiendo recursos gráficos.  

Desde la carpeta `Homestead`, hacemos `vagrant ssh`.

# 7. Instalación de dependencias y variables de entorno
Por desgracia, la clonación del repositorio no basta para que funcione, puesto que Evidentia hace uso de un gran número de librerías PHP y estas nunca se incluyen en Git.   

## 7.1 Instalación de dependencias
**Una vez dentro de la MV de Homestead**, hacemos     
`cd laravel`  
`composer install`
## 7.2 Archivos de entorno
Es necesario proporcionar un archivo `.env` de configuración básica. Por suerte, Laravel trae uno de ejemplo.    
**Una vez dentro de la MV de Homestead**, hacemos     
`cd laravel`  
`mv .env.example .env`

Ahora es necesario generar una `key` que proporcionará seguridad y robustez a la app.  
`php artisan key:generate` 

Por último, las líneas 9 a 14 del fichero `.env` deben ser sustituidas por las siguientes:
```
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=33060
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
DB_CHARSET=utf8
DB_COLLATION=utf8_unicode_ci
```

# 8. Crear y poblar la base de datos
**Una vez dentro de la MV de Homestead**, hacemos  
`cd laravel`  
## 8.1 Migración y seeder general
`php artisan evidentia:start`
## 8.2 Migración y seeder para una instancia en concreto
Ya que Evidentia soporta varias instancias de la misma app, es más rápido crear una instancia de desarrollo y saltar el paso del formulario en la administración.      

`php artisan evidentia:createinstance`     

Esto creará las tablas y las populará para una instancia en concreto.  

Si, por lo que sea, en el desarrollo o testeo se decidiera crear nuevas tablas (migraciones), basta con ejecutar el siguiente comando:  

`php artisan evidentia:reloadinstance`
### 8.2.1 Usuarios por defecto
Por defecto, las cuentas que se crean en la instancia por defecto son:
```
ESTUDIANTES
Usuario: alumno1
Pass: alumno1

Usuario: alumno2
Pass: alumno2

SECRETARIOS
Usuario: secretario1
Pass: secretario1

Usuario: secretario2
Pass: secretario2

COORDINADORES
Usuario: coordinador1
Pass: coordinador1

Usuario: coordinador2
Pass: coordinador2

COORDINADORES DE REGISTRO
Usuario: coordinadorregistro1
Pass: coordinadorregistro1

Usuario: coordinadorregistro2
Pass: coordinadorregistro2

PRESIDENTES
Usuario: presidente1
Pass: presidente1

Usuario: presidente2
Pass: presidente2

PROFESORES
Usuario: profesor1
Pass: profesor1

Usuario: profesor2
Pass: profesor2

ADMINISTRADOR DE INSTANCIAS
Usuario: admin@admin.com
Pass: admin
```

# 9. Comprobar que todo ha ido bien
Desde el navegador, acceder a la dirección `http://evidentia.test`  

Nota: si no realizamos el paso 5, la dirección es `http://192.168.10.10`

# 10. Consideraciones varias
## 10.1 Cambiar configuración en la máquina de Vagrant
Cualquier configuración que se haga en el archivo `Homestead.yaml` debe ir seguido de `vagrant reload --provision`
## 10.2 Salir de Vagrant
`exit`
## 10.3 Parar Vagrant
`vagrant halt`
## 10.4 Acceder a la base de datos mediante MySQL Workbench u otro gestor de BBDD
Los datos de acceso son los siguientes:
```
host: localhost
puerto: 33060
base de datos: homestead
usuario: homestead
contraseña: secret
```
