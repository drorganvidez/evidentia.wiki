# 0. Software necesario
Laravel proporciona una máquina virtual llamada **Homestead**. Para ello, es necesario tener el siguiente software instalado en la máquina donde se quiera desplegar Evidentia.
* [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Descargar Vagrant](https://www.vagrantup.com/downloads.html)

# 1. Clonar repositorio de Evidentia
`git clone https://github.com/drorganvidez/evidencia.git evidentia`

# 2. Descarga de Laravel Homestead
`vagrant box add laravel/homestead`  
`git clone https://github.com/laravel/homestead.git Homestead`

# 3. Configuración de Laravel Homestead
Crear archivo `Homestead.yaml` en la carpeta descargada mediante el comando anterior con la siguiente información:

