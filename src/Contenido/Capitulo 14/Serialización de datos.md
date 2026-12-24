A lo largo de este proyecto **hemos estado gestionando** nuestro modelo de datos usando clases, así que tiene sentido que **queramos guardar** estos objetos entre ejecuciones del programa. Los datos sobre la salud de los animales de nuestro zoo **no serían** especialmente útiles si **tuvieran** que introducirse cada vez que se ejecuta el programa. Desde luego **puedes usar** las clases de flujo (_stream_) de E/S (_I/O_) que **has aprendido** hasta ahora para almacenar datos de texto y binarios, pero todavía **tienes que averiguar** cómo meter los datos en el flujo de E/S y luego decodificarlos más adelante. **Hay** varios formatos de archivo como XML y CSV a los que **puedes estandarizarte**, pero a menudo **tienes que construir** la traducción tú mismo.

Alternativamente, **podemos usar** la serialización (_serialization_) para resolver el problema de cómo convertir objetos hacia y desde un flujo de E/S. La serialización **es** el proceso de convertir un objeto en memoria a un flujo de bytes. Del mismo modo, la deserialización **es** el proceso de convertir de un flujo de bytes a un objeto. La serialización **suele implicar** escribir un objeto en un formato almacenable o transmisible, mientras que la deserialización **es** el proceso recíproco. La siguiente imagen **muestra** una representación visual de serializar y deserializar un objeto `Giraffe` hacia y desde un archivo `giraffe.ser`.

![[Proceso de serialización.svg]]

En esta sección, **te mostramos** cómo Java **proporciona** mecanismos integrados para serializar y deserializar flujos de objetos de E/S directamente hacia y desde el disco, respectivamente.

### Aplicando la interfaz `Serializable`

Para serializar un objeto usando la API de E/S, el objeto **debe** implementar la interfaz `java.io.Serializable`. La interfaz `Serializable` **es** una interfaz marcador (_marker interface_), lo que **significa** que no **tiene** ningún método. Cualquier clase **puede** implementar la interfaz `Serializable` ya que no hay métodos requeridos que implementar.

> **Nota:** Dado que `Serializable` **es** una interfaz marcador sin miembros abstractos, ¿por qué no aplicarla a cualquier clase? Por lo general, solo **deberías** marcar como serializables las clases orientadas a datos. Las clases orientadas a procesos, como los flujos de E/S tratados en este capítulo o las instancias `Thread` que **viste** en el Capítulo 13, **suelen ser** malos candidatos para la serialización, ya que el estado interno de esas clases **tiende** a ser efímero o de corta duración.

El propósito de usar la interfaz `Serializable` **es** informar a cualquier proceso que intente serializar el objeto que **has tomado** los pasos adecuados para hacer el objeto serializable. Todos los tipos primitivos de Java se pueden serializar sin problema, y muchas de las clases integradas de Java con las que **has trabajado** a lo largo de este proyecto implementan `Serializable`. Por ejemplo, esta clase **puede** serializarse:

```Java
import java.io.Serializable;
public class Gorilla implements Serializable {
   private static final long serialVersionUID = 1L;
   private String name;
   private int age;
   private Boolean friendly;
   private transient String favoriteFood;
	
	// Se omiten los métodos getter, setter y toString()
}
```

En este ejemplo, la clase `Gorilla` **contiene** tres miembros de instancia (`name`, `age`, `friendly`) que **se guardarán** en un flujo de E/S si la clase **se serializa**. **Ten en cuenta** que, como `Serializable` **no forma** parte del paquete `java.lang`, **debe** importarse o referenciarse con el nombre del paquete. ¿Qué pasa con el campo `favoriteFood` que **está marcado** como `transient`? Cualquier campo marcado como `transient` **no se guardará** en un flujo de E/S cuando la clase **se serializa**. **Veremos** esto con más detalle a continuación.

> **Escenario del mundo real: Manteniendo un `serialVersionUID`**
>
> **Es** una buena práctica declarar una variable `static serialVersionUID` en cada clase que implementa `Serializable`. La versión **se almacena** con cada objeto como parte de la serialización. Luego, cada vez que la estructura de la clase **cambia**, este valor **se actualiza** o se incrementa.
>
> Quizá nuestra clase `Gorilla` **recibe** un nuevo miembro de instancia `Double banana`, o quizá el campo `age` **se renombra**. La idea es que una clase **puede haberse serializado** con una versión antigua de la clase y deserializarse con una versión nueva de la clase.
>
> El `serialVersionUID` **ayuda** a informar a la JVM que los datos almacenados **puede que no coincidan** con la nueva definición de la clase. Si **se encuentra** una versión antigua de la clase durante la deserialización, **puede lanzarse** una `java.io.InvalidClassException`. Alternativamente, algunas API **admiten** convertir datos entre versiones.

### Marcando datos como `transient`

El modificador `transient` **puede usarse** para datos sensibles de la clase, como una contraseña. **Hay** otros objetos a los que no **tiene** sentido serializar, como el estado de un `Thread` en memoria. Si el objeto **forma parte** de un objeto serializable, simplemente **lo marcamos** como `transient` para ignorar estos miembros de instancia seleccionados. ¿Qué **pasa** con los datos marcados como `transient` durante la deserialización? **Vuelven** a sus valores predeterminados de Java, como `0.0` para `double` o `null` para un objeto. **Verás** ejemplos de esto en breve cuando presentemos las clases de flujo de objetos.

> **Nota:** Marcar campos `static` como `transient` **tiene** poco efecto sobre la serialización. Además del `serialVersionUID`, solo **se serializan** los miembros de instancia de una clase. Una variable estática **conserva** su estado mientras la JVM **está en ejecución**, así que `transient` **se ignora**.

### Asegurándose de que una clase sea serializable

Como `Serializable` **es** una interfaz marcador, **podrías pensar** que no **hay** reglas para usarla. ¡No exactamente! Cualquier proceso que intente serializar un objeto **lanzará** una `NotSerializableException` si la clase no **implementa** correctamente la interfaz `Serializable`.

#### Cómo Hacer que una Clase Sea Serializable

- La clase **debe** marcarse como `Serializable`.
- Cada miembro de instancia de la clase **debe** ser serializable, estar marcado como `transient` o tener un valor `null` en el momento de la serialización.

**Ten cuidado** con la segunda regla. Para que una clase **sea** serializable, **debemos** aplicar la segunda regla de forma recursiva. ¿**Ves** por qué la siguiente clase `Cat` **no es** serializable?

```Java
public class Cat implements Serializable {
   private Tail tail = new Tail();
}

public class Tail implements Serializable {
   private Fur fur = new Fur();
}

public class Fur {}
```

`Cat` **contiene** una instancia de `Tail`, y ambas clases **están marcadas** como `Serializable`, así que ahí no hay problemas. Desafortunadamente, `Tail` **contiene** una instancia de `Fur` que no **está marcada** como `Serializable`. Cualquiera de los siguientes cambios **soluciona** el problema y **permite** que `Cat` **sea** serializable:

```Java
public class Tail implements Serializable {
   private transient Fur fur = new Fur();
}

public class Fur implements Serializable {}
```

**También podríamos** hacer que nuestros miembros de instancia `tail` o `fur` **tuvieran** el valor `null`, aunque esto **haría** que `Cat` **fuera** serializable solo para instancias particulares y no para todas las instancias.

> **Serializando Records**
>
> ¿**Crees** que este record **es** serializable?
>
> ```Java
> record Record(String name) {}
> ```
>
> **No es** serializable porque no **implementa** `Serializable`. Un record **sigue** las mismas reglas que los demás tipos de clase con respecto a si **puede** serializarse. Por lo tanto, este sí **puede**:
>
> ```Java
> record Record(String name) implements Serializable {}
> ```

### Almacenando datos con `ObjectOutputStream` e `ObjectInputStream`

La clase `ObjectInputStream` **se usa** para deserializar un objeto, mientras que `ObjectOutputStream` **se usa** para serializar un objeto. **Son** flujos de alto nivel que operan sobre flujos de E/S existentes. Si bien ambas clases **contienen** una serie de métodos para tipos de datos integrados como las primitivas, los dos métodos que **necesitas conocer** para el examen **son** los relacionados con el trabajo con objetos.

```Java
// ObjectInputStream
public Object readObject() throws IOException, ClassNotFoundException

// ObjectOutputStream
public void writeObject(Object obj) throws IOException
```

**Ten en cuenta** los parámetros, los tipos de retorno y las excepciones lanzadas. A continuación **presentamos** un método de ejemplo que serializa una `List` de objetos `Gorilla` a un archivo:

```Java
void saveToFile(List<Gorilla> gorillas, File dataFile) throws IOException {
   try (var out = new ObjectOutputStream(new BufferedOutputStream(new FileOutputStream(dataFile)))) {
      for (Gorilla gorilla : gorillas)
         out.writeObject(gorilla);
   }
}
```

**Bastante fácil**, ¿verdad? **Observa** que **empezamos** con un flujo de archivo, **lo envolvemos** en un flujo de E/S con búfer para mejorar el rendimiento y luego **lo envolvemos** con un flujo de objetos. Serializar los datos **es** tan simple como pasarlo a `writeObject()`.

Una vez que los datos **están almacenados** en un archivo, **podemos deserializarlos** usando el siguiente método:

```Java
List<Gorilla> readFromFile(File dataFile) throws IOException, ClassNotFoundException {
   var gorillas = new ArrayList<Gorilla>();
   try (var in = new ObjectInputStream(new BufferedInputStream(new FileInputStream(dataFile)))) {
      while (true) {
         var object = in.readObject();
         if (object instanceof Gorilla g)
            gorillas.add(g);
      }
   } catch (EOFException e) {
      // File end reached
   }
   return gorillas;
}
```

Ah, **no era** tan simple como nuestro método `save`, ¿verdad? Al llamar a `readObject()`, `null` y `-1` no **tienen** ningún significado especial, ya que alguien **puede haber serializado** objetos con esos valores. A diferencia de nuestras técnicas anteriores para leer de un flujo de entrada, **necesitamos usar** un bucle infinito para procesar los datos, el cual **lanza** una `EOFException` cuando **se alcanza** el final del flujo de E/S.

> **Consejo:** Si tu programa **sabe** el número de objetos que hay en el flujo de E/S, **puedes llamar** a `readObject()` un número fijo de veces en lugar de usar un bucle infinito.

Dado que el tipo de retorno de `readObject()` **es** `Object`, **necesitamos comprobar** el tipo antes de obtener acceso a las propiedades de `Gorilla`. **Observa** que `readObject()` **declara** una `ClassNotFoundException` verificada ya que la clase **puede que no esté** disponible durante la deserialización. El siguiente fragmento de código **muestra** cómo llamar a los métodos de serialización:

```Java
var gorillas = new ArrayList<Gorilla>();
gorillas.add(new Gorilla("Grodd", 5, false));
gorillas.add(new Gorilla("Ishmael", 8, true));
File dataFile = new File("gorilla.ser");
saveToFile(gorillas, dataFile);
var gorillasFromDisk = readFromFile(dataFile);
System.out.print(gorillasFromDisk);
```

Suponiendo que el método `toString()` **estuvo** debidamente sobreescrito en la clase `Gorilla`, esto **imprime** lo siguiente en tiempo de ejecución:

```
[[name=Grodd, age=5, friendly=false], [name=Ishmael, age=8, friendly=true]]
```

> **Nota:**: `ObjectInputStream` **hereda** de `InputStream` el método `available()`, y **podrías pensar** que sirve para comprobar el final del flujo de E/S en vez de esperar una `EOFException`. Desafortunadamente, este método solo **devuelve** una estimación del número de bytes que se **pueden leer** sin que el hilo actual tenga que esperar (bloquearse). En otras palabras, puede **devolver** `0` aunque todavía queden bytes por leer.

### Comprendiendo el proceso de creación de la deserialización

Para el examen, **necesitas comprender** cómo **se crea** un objeto deserializado. Cuando **deserializas** un objeto, el constructor de la clase serializada, junto con cualquier inicializador de instancia, no **se llama** cuando el objeto **se crea**. Java **llamará** al constructor sin argumentos de la primera clase padre no serializable que **pueda encontrar** en la jerarquía de clases. En nuestro ejemplo `Gorilla`, este **sería** simplemente el constructor sin argumentos de `Object`. Como **indicamos** antes, cualquier campo `static` o `transient` **se ignora**. Los valores que no **se proporcionen** **recibirán** su valor predeterminado de Java, como `null` para `String` o `0` para los valores `int`.

**Echemos** un vistazo a una nueva clase `Chimpanzee` que tiene una clase padre que no **es** `Serializable`. Esta vez **sí listamos** los constructores para ilustrar cuál **se usa** durante la deserialización.

```Java
// Mammal.java
public class Mammal {
   private int id;

    public Mammal() {
       this.id = 4;
    }

    // Se omiten los métodos getter, setter y toString()
}

// Chimpanzee.java
import java.io.Serializable;

public class Chimpanzee extends Mammal implements Serializable {
   private static final long serialVersionUID = 2L;
   private transient String name;
   private transient int age = 10;
   private static char type = 'C';
   { this.age = 14; }

    public Chimpanzee() {
       this("Unknown", 12, 'Q');
    }

    public Chimpanzee(String name, int age, char type) {
       this.name = name;
       this.age = age;
       this.type = type;
       setId(9);
    }

    // Se omiten los métodos getter, setter y toString()
}
```

Supongamos que **reescribimos** nuestros métodos anteriores de serialización y deserialización para procesar un objeto `Chimpanzee` en lugar de un objeto `Gorilla`, ¿qué **crees** que **imprime** lo siguiente?

```Java
var chimpanzees = List.of(new Chimpanzee("Ham", 2, ’A’), new Chimpanzee("Enos", 3, ’B’));
File dataFile = new File("chimpanzee.ser");
System.out.println("Original: " + chimpanzees);

saveToFile(chimpanzees, dataFile);
var chimpanzeesFromDisk = readFromFile(dataFile);
System.out.println("From Disk: " + chimpanzeesFromDisk);
```

**Piénsalo**. Venga, **te esperamos**. ¿**Listo** para la respuesta? Pues para empezar, ninguno de los miembros de instancia **se serializa** a un archivo. Las variables `name` y `age` **están** ambas marcadas como `transient`, mientras que la variable `type` **es** `static`. **Accedemos** a propósito a la variable `type` usando `this` para ver si **estabas** prestando atención.

Durante la deserialización, ninguno de los constructores de `Chimpanzee` **se llama**. Incluso el constructor sin argumentos que **establece** los valores `[name=Unknown, age=12, type=Q, id=8]` **se ignora**. El inicializador de instancia que **establece** `age` en 14 tampoco **se ejecuta**.

En este caso, la variable `name` **se inicializa** en `null` ya que ese **es** el valor predeterminado para `String` en Java. Del mismo modo, la variable `age` **se inicializa** en `0`. Sin embargo, la superclase de `Mammal` no **es** `Serializable`, así que **se llama** al constructor predeterminado y `id` **se establece** en `4`. El programa **imprime** lo siguiente, suponiendo que el método `toString()` **está** implementado:

```
Original: [[name=Ham, age=2, type=B, id=9, [name=Enos, age=3, type=B, id=9]

From Disk: [[name=null, age=0, type=B, id=4, [name=null, age=0, type=B, id=4]
```

¿Qué pasa con la variable `type`? Como **es** `static`, **mostrará** el valor que **se estableció** por última vez. Si los datos **se serializan** y **se deserializan** dentro de la misma ejecución, **mostrará** `B`, ya que ese **fue** el último `Chimpanzee` que **creamos**. Por otro lado, si el programa **realiza** la deserialización y la impresión al inicio, **imprimirá** `C`, ya que ese **es** el valor con el que la clase **se inicializa**.

Para el examen, **asegúrate** de **entender** que el constructor y cualquier inicialización de instancia definidos en la clase serializada **se ignoran** durante el proceso de deserialización. Java solo **llama** al constructor de la primera clase padre no serializable en la jerarquía de clases.

Por último, **agreguemos** una subclase:

```Java
public class BabyChimpanzee extends Chimpanzee {
	private static final long serialVersionUID = 3L;
	private String mother = "Mom";

    public BabyChimpanzee() { super(); }

    public BabyChimpanzee(String name, char type) {
       super(name, 0, type);
    }
    // Se omiten los métodos getter, setter y toString()
}
```

**Observa** que esta subclase `BabyChimpanzee` **es** serializable porque la superclase `Chimpanzee` **ha implementado** `Serializable`. Ahora **tenemos** una variable de instancia adicional. El código para serializar y deserializar **permanece** igual. **Incluso podemos** seguir convirtiendo a `Chimpanzee` porque este **es** una subclase.

### Personalizando la serialización

Normalmente, las reglas que **obtienes** de forma predeterminada con la serialización **son** suficientes. Sin embargo, **puedes controlar** el proceso de serialización con un detalle más fino. Para personalizar la serialización, simplemente **define** métodos `private` en tu clase `Serializable` con firmas específicas. Estos métodos no **son** realmente sobreescrituras, pero **se llaman** automáticamente como parte del proceso de serialización. Es común **empezar** llamando a `defaultReadObject()` al principio del método `readObject()` y a `defaultWriteObject()` al final del método `writeObject()`. Estos **manejan** los comportamientos de serialización predeterminados.

```Java
public class Fish implements Serializable {
   private String name;
   private transient int fins;
   …
   private void readObject(ObjectInputStream in) throws ClassNotFoundException, IOException {
      in.defaultReadObject();

       // lógica personalizada
       this.fins = 10;
   }
   private void writeObject(ObjectOutputStream out)
         throws IOException {
      // lógica personalizada
      this.name = "Nemo";
      out.defaultWriteObject();
   } }
```

En este ejemplo, a la variable `transient` `fins` **se le da** un valor predeterminado de `10` cada vez que **se lee** del disco. Al escribir en disco, el valor de `name` **se reemplaza** dentro del objeto por `"Nemo"`, que después **se guarda** en disco.
