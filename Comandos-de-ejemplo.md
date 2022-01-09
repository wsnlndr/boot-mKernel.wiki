Para sistemas de 64bits un ejemplo de compilación generico.
$ nasm -f elf64 -o ArchivoCompilado.o ArchivoFuente.asm

Para sistemas de 32bits un ejemplo de compilación generico.
$ nasm -f elf -o ArchivoCompilado.o Archivofuente.asm

Para compilar un sector de arranque, lo compilaremos como un archivo de tipo binario plano.
nasm ArchivoFuente.asm -f bin -o Arranque.bin

El archivo *.bin generado despues de la compilación convertimos en imagen de disco.

dd if=Arranque.bin of=arranque.img count=1 seek=0
Y si además tenemos un archivo kernel a parte del arranque...

Podemos usar el mismo comando anterior pero cambiaremos algún parámetros del programa "dd".

El parámetro seek es el equivalente al sector del disco, la diferencia con el comando anterior es que usa el sector 0 del disco duro,
lógico sabiendo que es el arranque.

dd if=kernel.bin of=arranque.img bs=512 count=1 seek=1

Listando las arquitecturas y formatos soportados por Nasm.
$ nasm -hf

Para enlazar un archivo binario de tipo ELF.
$ ld -o ArchivoBinario Archivo.o