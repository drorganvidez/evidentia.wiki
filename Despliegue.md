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
    - map: **RUTA_PROYECTO_EVIDENTIA_CLONADO**
      to: /home/vagrant/laravel

sites:
    - map: evidentia.test
      to: /home/vagrant/laravel/public

databases:
    - homestead
```
Importante: cambiar **RUTA_PROYECTO_EVIDENTIA_CLONADO** por la ruta correcta donde clonaste el repositorio de Evidentia.

