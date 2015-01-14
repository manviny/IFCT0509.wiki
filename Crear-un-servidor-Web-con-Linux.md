##Crear un servidor Web con Linux

Vamos a crear un Servidor Web con apache en una máquina virtual con Linux Ubuntu. Si estamos virtualizando con vmware o virtualbox debemos poner la red en modo bridge o modo puente respectivamente.   

Seguiremos los siguientes pasos:

```bash
# refrescar listado de paquetes
sudo apt-get update
# actualizar paquetes
sudo apt-get upgrade
# isntalar apache
sudo apt-get install apache2
# comprobar nuestra ip
ifconfig
```