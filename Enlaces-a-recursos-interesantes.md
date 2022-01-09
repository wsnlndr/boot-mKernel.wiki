http://www.brokenthorn.com/Resources/OSDevIndex.html
 
https://appusajeev.wordpress.com/2011/01/27/writing-a-16-bit-real-mode-os-nasm/
 
Enlace a un proyecto bastante completo, con muchos comentarios de la mayoría de lineas de código.
http://www.osdever.net/bkerndev/bkerndev.zip
 
Aunque está compilado en el lado oscuro de M$, tiene una imagen precompilada para ver que es lo que hace y que no es gran cosa, pero los comentarios del código valen muy bien para ver por donde van los tiros en lo que concierne a la configuración de IRQ's, pantalla, teclado, timer y alguna cosa mas, modificar los comandos de compilación para usarlos en GNU no debería ser complicado.
 
Además, funciona con Grub, así se logra el tener posibilidades de arranque de mas de un sistema si es lo que se desea.
 
Para probar la imagen precompilada he usado QEmu con la linea -> qemu-system-i386 -fda dev_kernel_grub.img
 
En este caso ha hecho falta el parámetro "-fda" para que la imagen fuera cargada a modo de disco de 3,5 en vez de imagen de disco duro.
 
Enlace al tutorial explicativo acerca de este proyecto de Brandon F.
http://www.osdever.net/tutorials/view/brans-kernel-development-tutorial
 
Listado de recursos y tutoriales (en ingles) mas que interesantes del mismo sitio web.
http://www.osdever.net/tutorials/
 
Un compendio de información relativa al tema tratado.
http://wiki.osdev.org/Main_Page
 
Código de ayuda masticado.
http://sourceforge.net/projects/clicker/
http://clicker.cvs.sourceforge.net/viewvc/clicker/c32-lxsdk/kernel/src/sosflppy/
http://clicker.cvs.sourceforge.net/viewvc/clicker/c32-lxsdk/kernel/src/sosflppy/boot.asm?view=markup
http://sourceforge.net/projects/asmadian/?source=recommended
 
Foro de ayuda Nasm.
http://forum.nasm.us/
 
Mas recursos de la mano de Anthony LineBerry.
http://ominos.sourceforge.net/index.php
http://sourceforge.net/p/ominos/code/HEAD/tree/branches/Anthony/ominos/