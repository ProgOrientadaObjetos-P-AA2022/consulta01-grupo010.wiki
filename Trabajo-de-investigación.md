**UNIVERSIDAD TECNICA PARTICULAR DE LOJA**
-
*Trabajo de consulta*

*Estudiantes*:
+ Carolina Alvarado.
+ Kevin Barrazueta.

*Carrera:* Computación

*Materia:* Programacion Orientada a objetos.

###  USO DEL LENGUAJE DE PYTHON
![python logo](https://www.pngall.com/wp-content/uploads/2016/05/Python-Logo-Free-Download-PNG.png)

#### ¿Qué es python?
> Python es considerado un lenguaje de programación de alto nivel orientado a objetos, la misma tiene una semántica dinámica integrada que esta especializada en el desarrollo web y aplicaciones informáticas. Soporta el uso de módulos y paquetes, lo que significa que los programas pueden ser diseñados en un estilo modular y el código puede ser reutilizado en varios proyectos. [mas info](https://www.cursosaula21.com/que-es-python/)

> Python es relativamente simple, por lo que es fácil de aprender, ya que requiere una sintaxis única que se centra en la legibilidad. Los desarrolladores pueden leer y traducir el código Python mucho más fácilmente que otros lenguajes.

#### ¿Cómo funciona python?
> El lenguaje de programación **Python** utiliza módulos de código que son intercambiables en lugar de una larga lista de instrucciones que era estándar para los lenguajes de programación funcional, esta implementación estándar es conocida como **cpython**. En realidad, lo convierte en algo llamado código de byte. Este código de bytes no puede ser entendido por la CPU. Así que necesitamos un intérprete llamado Máquina Virtual Python (PVM) que ejecuta los códigos de bytes. [mas info](https://www.cursosaula21.com/que-es-python/)


**USO DE CLASES, OBJETOS Y CONSTRUCTORES EN PYTHON**
-
#### USO DE CLASES
> Las clases disponen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo *tipo de objeto*, permitiendo crear nuevas instancias de ese tipo. 

> Cada instancia perteneciente a la clase puede tener atributos adjuntos para mantener su estado y de igual manera también métodos para modificar su estado. Las clases de Python proveen todas las características de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre. [mas info](https://docs.python.org/es/3/tutorial/classes.html#:~:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo)

**¿Cómo creamos una clase en python?**

+ Podemos crear una clase en Python de manera muy sencilla, usando únicamente dos líneas de código con uso de la palabra *class* 

~~~
class MiClase:
    pass
~~~

+ Podemos añadir atributos de clase. En este caso tenemos atributos generales que pertenecen a la clase.

~~~
class MiClase:
    atributo1 = "a"
    atributo2 = "b"
~~~

#### USO DE LOS CONSTRUCTORES
> Se utilizan generalmente para crear instancias de un objeto. La tarea de los constructores es asignar valores a los datos de la clase cuando se crea un objeto de la clase. En Python, el método **__init __()** se lo usa para constructor y es siempre que se llama cuando se crea un objeto.  [mas info](https://es.acervolima.com/constructores-en-python/)

**Existen dos tipos de constructores:**

+ *Constructor predeterminado:* Es un constructor simple que no acepta ningún argumento, tiene solo un argumento que es una referencia a la instancia que se está construyendo. 

~~~
class HolaMundo: 
    def __init__(self): 
        self.hola = "HolaMundo"
  
    def print_hola(self): 
        print(self.hola) 
  
obj = HolaMundo() 
obj.print_hola()
~~~
Y como salida obtenemos: 
~~~
HolaMundo
~~~

+ *Constructor parametrizado:* Este constructor contiene parametros. Toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el resto de los argumentos son proporcionados por el programador
~~~
class Suma: 
    n1 = 0
    n2 = 0
    res = 0

    def __init__(self, f, s): 
        self.n1 = f 
        self.n2 = s 
      
    def mostrar(self): 
        print("Sumando 1 = " + str(self.n1)) 
        print("Sumando 2 = " + str(self.n2)) 
        print("Suma de los dos números = " + str(self.res)) 
  
    def calcular(self): 
        self.res = self.n1 + self.n2
  
obj = Suma(500, 150) 
obj.calcular() 
obj.mostrar()
~~~
Y como salida obtenemos: 
~~~
650
~~~

#### USO DE LOS OBJETOS
> Como hemos mencionado anteriormente los objetos sirven para nuestro propio tipo de datos, es considerado el principal bloque de desarrollo para Python, el cual es un lenguaje de programación orientado a objetos.

Vamos a crear una clase de nombre Persona, con unos cuantos atributos.
~~~
Class Persona:
    nombre = "Carlos"
    apellido = "Alvarez"
~~~

A continuación creamos nuestro objeto **estudiante** con de tipo **Persona**

~~~
estudiante = Persona()
~~~

**CONCLUSION**
-
Python es un lenguaje de programación mucho mas sencillo de utilizar en cuanto a lo que es la *Programación Orientada a objetos*, sin embargo, debemos tener en claro como es que funciona cada palabra y cada metodo.