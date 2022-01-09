**Herramientas recomendadas.**

Nasm - Recomendado para lenguaje ensamblador, por que es libre, tiene mucha documentación y trabaja con muchas tipos de archivos, hay mas alternativas a Nasm y posiblemente algún otro es mejor, pero este está muy extendido y por eso se recomienda.
GCC - Recomendado para lenguaje C, por que es libre, tienen una documentación extensa, y por que es sexy =)
Qemu  - Recomendado para emular un sistema con el que hacer nuestras pruebas.
Un editor de texto - Cualquiera vale.
Ganas - Eso depende de cada uno.
 

**Instalación de las herramientas. **

Con este comando instalamos lo necesario para empezar a compilar.
Creo que otras herramientas ya se encuentran disponibles por defecto en el sistema, como dd o ld.
Aunque no estoy seguro de si es así, que vienen por defecto o se instalan con build-essential.

sudo aptitude install nasm build-essential
Con este comando lo podemos instalar Qemu para hacer nuestras pruebas al momento.

apt-get install qemu qemu-kvm libvirt-bin
El editor de texto, a elección de cada uno, yo uso Gedit.