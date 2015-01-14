
Crear un maquina virtual

Creamos un servidor Wed apache en una maquina virtual con linux ubuntu.Si estamos virtualizando con vmware o virtualbox debemos poner en red en modo bridge o modo puente respectivamente.
Seguiremos los siguientes pasos:
 refrescar listado de paquetes
 
sudo apt-get update
actualizar paquetes
sudo apt-get upgrade
instalar apache
sudo apt-get install apache 2
comprobar nuestra ip
igconfig  