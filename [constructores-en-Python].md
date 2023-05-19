Realizar una consulta bibliográfica sobre el tema. 
Usar al menos dos fuentes bibliográficas

Los constructores se utilizan para poder crear instancias sobre los objetos de una clase. La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase. Cuando un objeto se crea en Python, se inicializa el constructor con la siguiente instrucción: def _ _ init_ _ (self).

Existen dos tipos de constructores: uno es el constructor por defecto, al cual no se puede agregar ningún argumento; mientras que el segundo constructor, el constructor parametrizado, cuando ingresa su primer parámetro siempre es el propio objeto, es decir, self. El resto de parámetros los ingresa el usuario o programador. 

Es muy fácil definir un constructor en Python. Para ello utilizamos la instrucción def _ _ init_ _ (self) y, siguiendo la información brindada sobre el segundo tipo de constructor, lo construimos de la siguiente forma:

def _ _init_ _ (self, numero):
if isinstance (numero, int): 
self.valor = numero
self.cadena = self.int_a_romano( )

Como puedes observar en la representación anterior, nos encontramos con el método init, que define el constructor de la clase; los dos parámetros, que son el self y el número, además del desarrollo o cuerpo de este constructor. (KeepCoding, 2022)

Python también permite la programación orientada a objetos, que es un paradigma de programación en la que los datos y las operaciones que pueden realizarse con esos datos se agrupan en unidades lógicas llamadas objetos.

Los objetos suelen representar conceptos del dominio del programa, como un estudiante, un coche, un teléfono, etc. Los datos que describen las características del objeto se llaman atributos y son la parte estática del objeto, mientras que las operaciones que puede realizar el objeto se llaman métodos y son la parte dinámica del objeto.
La programación orientada a objetos permite simplificar la estructura y la lógica de los grandes programas en los que intervienen muchos objetos que interactúan entre si.

Ejemplo. Una tarjeta de crédito puede representarse como un objeto:
Atributos: Número de la tarjeta, titular, balance, fecha de caducidad, pin, entidad emisora, estado (activa o no), etc.
Métodos: Activar, pagar, renovar, anular.
(Alf, 2021)

Bibliografía
Alf. (8 de mar de 2021). aprendeconalf. Obtenido de https://aprendeconalf.es/docencia/python/manual/objetos/

KeepCoding, R. (27 de junio de 2022). keepcoding. Obtenido de https://keepcoding.io/blog/como-definir-un-constructor-en-python/#Que_es_un_constructor_en_Python


