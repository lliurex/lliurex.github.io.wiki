Estos veteranos lenguajes son los empleados en prácticamente todas las piezas clave de Linux aunque entrañan muchas dificultades. Complejos a la par de necesarios, hemos decidido crear una guía de buenas prácticas para que los proyectos que acometamos con estos lenguajes lleguen a buen puerto.

# Lenguajes distintos 
Es importante tener claro que se trata de dos lenguajes distintos, con compiladores distintos y distintas librerías. Es común creer que C++ es C con objetos, la realidad es que C++ implementa un subconjunto de C y es en gran medida compatible con este, pero nunca al 100%. Además si se trata de un entorno donde solo se emplea C, estaríamos arrastrando dependencias de C++ de forma innecesaria.

Por ejemplo, si estamos haciendo un plugin de PAM, estamos hablando de C, con lo que compilamos con GCC y usamos sus librerías.
```
#include <stdio.h>

int main(int argc,char* argv[])
{
    printf("Hello world\n");
    return 0;
}
```
En C++ tendríamos algo como esto:
```
#include <iostream>

int main(int argc,char* argv[])
{
    std::cout<<"Hello world"<<std::endl;
    return 0;
}
```
Como se ha comentado antes, desde C++ se puede hacer uso de la librería ANSI C, pero intentaremos hacer las cosas usando las funciones de la librería estándar de C++ en la medida de lo posible. Generalmente son mas fáciles de usar y manejan mejor los errores, algo especialmente cierto en el tratamiento de cadenas.

# Librerías
Tomamos como base de que estamos haciendo una distribución de Linux y salvo requisitos puntuales, las aplicaciones no necesitan ser portables a otros sistemas operativos, con lo cual, siempre vamos a contar con estas librerías:

* ANSI C (glibc)
* Estándar C++ (libstdc++)
* POSIX
* Linux

Gran parte de la funcionalidad específica de Linux se ofrece mediante la interfaz de /dev, /proc o /sysfs. Como se ha mencionado antes asumamos sin miedo que va a estar ahí siempre y hagamos uso del potencial que Linux ofrece.

## Librerías de terceros
En la medida de lo posible evitaremos arrastrar dependencias. Las dependencias de terceros pueden traer problemas, por ejemplo: Licencias incompatibles, cambios de API, paradigmas diferentes, complejidad en la construcción. Usaremos una librería de terceros cuando exista un buen motivo, como puede ser el caso de xmlrpc o Qt. Para una simple función es mucho mas práctico hacerla nuestra que arrastrar toda la librería, incluso un copia-pega respetando la autoría. De esta forma se reducen las dependencias, se agiliza la compilación y la depuración. No obstante es una linea gris.

## Librerías gráficas
Empleamos Qt para las aplicaciones gráficas ya que hemos adoptado Plasma como escritorio, no usamos Gtk mas que para casos concretos.

## Qt
Qt está separada en diversos módulos, uno de ellos es QtCore. Proporciona la clase QObject a partir de la cual se cimienta todo Qt y prácticamente todo un framework completo con contenedores, señales, hilos... Antaño tenía su razón de ser, pero hoy en día con C++17 se puede prescindir en gran medida. Es una librería muy grande, con un estilo desfasado que requiere de mecanismos de pre-procesado de cabeceras que a veces dan problemas, además de complicar la construcción del proyecto.

En aplicaciones de consola y servicios desaconsejamos su uso en la medida de lo posible.

## KDE Frameworks
Aunque no está muy bien documentada, provee algunas buenas utilidades por encima de Qt. Por ejemplo, ayuda a crear aplicaciones que encajan con las lineas visuales de Plasma o a usar las traducciones de gettext. 

## Edupals base toolkit
Esta es una pequeña librería que estamos desarrollando que pretender cubrir algunas de las necesidades que no cubren las librerías estándar de C++ a la vez que facilita el acceso a algunas interfaces de Linux como puede ser el caso de /proc.

Este base toolkit no depende de terceras librerías con el fin de tener una huella pequeña, tal y como se ha mencionado con anterioridad. Es especialmente útil en aplicaciones no gráficas.

# Consola
## stdin, stdout, stderr
Hagamos un uso correcto de los _file-descriptors_ estándar. La entrada (si la hay) la hacemos por stdin, por stdout sólo aquellas datos de salida que tengan algún valor, y los mensajes de depuración los restringimos a stderr. Esto afecta especialmente al print de python y al printf de C. En C++ podemos usar cerr o clog para mostrar mensajes en stderr y no usar cout a discreción.