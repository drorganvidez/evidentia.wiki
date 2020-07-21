# 0. Software necesario
Laravel proporciona una máquina virtual llamada **Homestead**. Para ello, es necesario tener el siguiente software instalado en la máquina donde se quiera desplegar Evidentia.
* [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Descargar Vagrant](https://www.vagrantup.com/downloads.html)

# 1. Clonar repositorio de Evidentia
`git clone https://github.com/drorganvidez/evidencia.git evidentia`

# 2. Descarga de Laravel Homestead
`vagrant box add laravel/homestead`  
`git clone https://github.com/laravel/homestead.git Homestead`  
`cd Homestead`

# 3. Configuración de Laravel Homestead
Crear archivo `Homestead.yaml` en la carpeta `Homestead` creada mediante el comando anterior con la siguiente información:
```
---
ip: "192.168.10.10"
memory: 2048
cpus: 2
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: RUTA_PROYECTO_EVIDENTIA_CLONADO
      to: /home/vagrant/laravel

sites:
    - map: evidentia.test
      to: /home/vagrant/laravel/public

databases:
    - homestead
```
Importante: cambiar **RUTA_PROYECTO_EVIDENTIA_CLONADO** por la ruta correcta donde clonaste el repositorio de Evidentia.

# 4. Puesta en marcha de Vagrant
Desde la carpeta `Homestead`, hacemos:
`vagrant up`
Esto leerá el archivo de configuración `Homestead.yaml` y creará una MV con dicha configuración. Suele tardar unos minutos la primera vez.

# 5. Configuración de host virtuales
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
Es de suma utilidad poder acceder mediante terminal a la máquina virtual para hacer uso de los comandos propios de Laravel. No en vano, no deja de ser un Ubuntu virtualizado, con la ventaja de poder trabajar desde tu máquina local y no depender de la virtualización de un escritorio consumiendo recursos gráficos. Desde la carpeta `Homestead`, hacemos `vagrant ssh`

# 7. Crear y poblar la base de datos
**Una vez dentro de la MV de Homestead**, hacemos  
`cd laravel`  
`php artisan migrate --path database/migrations/develop`  
`php artisan db:seed --class=DevelopSeeder`  
Esto creará las tablas y las populará para una instancia en concreto. 
## 7.1 Usuarios por defecto
Por defecto, las cuentas que se crean para su posterior testeo son:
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
# 8. Comprobar que todo ha ido bien
Desde el navegador, acceder a la dirección `http://evidentia.test`

# 9. Consideraciones varias
## 9.1 Cambiar configuración en la máquina de Vagrant
Cualquier configuración que se haga en el archivo `Homestead.yaml` debe ir seguido de `vagrant reload --provision`
## 9.2 Salir de Vagrant
`exit`
## 9.3 Parar Vagrant
`vagrant halt`
## 9.4 Acceder a la base de datos mediante MySQL Workbench u otro gestor de BBDD
Los datos de acceso son los siguientes:
```
host: localhost
puerto: 33060
base de datos: homestead
usuario: homestead
contraseña: secret
```
