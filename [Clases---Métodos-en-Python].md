[Clases - Métodos en Python] 
Realizar una consulta bibliográfica sobre el tema. Usar al menos dos fuentes bibliográficas
Las clases proveen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas. Es una mezcla de los mecanismos de clases encontrados en C++ y Modula-3. Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre. Los objetos pueden tener una cantidad arbitraria de datos de cualquier tipo. Igual que con los módulos, las clases participan de la naturaleza dinámica de Python: se crean en tiempo de ejecución, y pueden modificarse luego de la creación.

En terminología de C++, normalmente los miembros de las clases (incluyendo los miembros de datos), son públicos (excepto ver abajo Variables privadas), y todas las funciones miembro son virtuales. Como en Modula-3, no hay atajos para hacer referencia a los miembros del objeto desde sus métodos: la función método se declara con un primer argumento explícito que representa al objeto, el cual se provee implícitamente por la llamada. Como en Smalltalk, las clases mismas son objetos. Esto provee una semántica para importar y renombrar. A diferencia de C++ y Modula-3, los tipos de datos integrados pueden usarse como clases base para que el usuario los extienda. También, como en C++ pero a diferencia de Modula-3, la mayoría de los operadores integrados con sintaxis especial (operadores aritméticos, de sub-índice, etc.) pueden volver a ser definidos por instancias de la clase. (Foundation, 2023)
Python es un lenguaje multiparadigma, que soporta programación orientada a objetos (POO), siendo las clases y los objetos sus principales bloques de desarrollo. Las clases son los modelos sobre los cuáles se construirán nuestros objetos, mientras que los objetos son instancias de esa clase.

Por ejemplo, vamos a crear la clase «Persona», con dos atributos, «nombre» y «edad». A continuación, creamos un objeto de esa clase: Pablo, 30 años.
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-sebastianmend/assets/130588370/35920807-26d0-4e36-b93e-7121c6edf9da)

 
Los métodos son acciones o funciones que puede realizar un objeto. Al igual que Python ofrece una serie de funciones «built-in», también pone a nuestra disposición un conjunto de métodos ya creados. Estos métodos dependen del tipo de objeto con el que estemos trabajando.

Los objetos en Python pueden ser de distintos tipos:

cadena de caracteres (string)
booleanos (booleans)
números enteros (integer)
números decimales (float)
listas (list)
Por ejemplo, para los objetos tipo cadena de caracteres, tenemos métodos como :

capitalize(), que convierte en mayúscula la primera letra de la cadena
index(), que busca determinado carácter en la cadena y devuelve su posición
split(), que divide la cadena según el separador que indiquemos y la convierte en un lista
title(), que convierte el primer carácter de cada palabra en mayúsculas
etc (Santos, 2020)

Bibliografía
Foundation, P. S. (18 de 05 de 2023). python. Obtenido de https://docs.python.org/es/3/tutorial/classes.html

Santos, P. R. (13 de 05 de 2020). Telefónica Tech. Obtenido de https://empresas.blogthinkbig.com/python-para-todos-metodo-vs-funcion/



