Archivos, rutas (_paths_), flujos de E/S (_I/O_): ¡has trabajado con mucho a lo largo de este capítulo! En esta sección final, **cubrimos** algunas características avanzadas de los flujos de E/S y NIO.2 que **pueden ser** bastante útiles en la práctica, ¡y que **han aparecido** de vez en cuando en el examen!

### Manipulando los flujos de entrada

Todas las clases de flujo de entrada **incluyen** los siguientes métodos para manipular el orden en que los datos **se leen** de un flujo de E/S:

```Java
// InputStream and Reader
public boolean markSupported()
public void mark(int readLimit)
public void reset() throws IOException
public long skip(long n) throws IOException
```

Los métodos `mark()` y `reset()` **devuelven** un flujo de E/S a una posición anterior. Antes de llamar a cualquiera de estos métodos, **deberías** llamar al método `markSupported()`, que retorna `true` solo si `mark()` **está soportado**. El método `skip()` **es** bastante sencillo; básicamente **lee** datos del flujo de E/S y **descarta** el contenido.

> **Nota:** No todas las clases de flujo de entrada soportan `mark()` y `reset()`. **Asegúrate** de llamar `markSupported()` en el flujo de E/S antes de llamar a estos métodos, o se lanzará una excepción en tiempo de ejecución.

#### Marcando datos

Supongamos que tenemos una instancia de `InputStream` cuyos siguientes valores son LION. **Considera** el siguiente fragmento de código:

```Java
public void readData(InputStream is) throws IOException {
   System.out.print((char) is.read());    // L
   if (is.markSupported()) {
      is.mark(100); // Marca hasta 100 bytes
      System.out.print((char) is.read()); // I
      System.out.print((char) is.read()); // O
      is.reset();   // Restablece el flujo a la posición anterior a I
   }
   System.out.print((char) is.read());    // I
   System.out.print((char) is.read());    // O
   System.out.print((char) is.read());    // N
}
```

El fragmento de código **imprimirá** `LIOION` si `mark()` **está soportado** y `LION` en caso contrario. **Es una buena práctica** organizar tus operaciones `read()` de modo que el flujo de E/S **termine** en la misma posición, independientemente de si `mark()` **está soportado**.

¿Y el valor 100 que **pasamos** al método `mark()`? A este valor **se le llama** `readLimit`. **Le indica** al flujo de E/S que **esperamos** llamar a `reset()` después de como máximo 100 bytes. Si nuestro programa **llama** a `reset()` después de haber leído más de 100 bytes desde que llamó a `mark(100)`, podría lanzar una excepción, dependiendo de la clase del flujo de E/S.

> **Nota:** En realidad, `mark()` y `reset()` no **están devolviendo** los datos al flujo de E/S, sino que **están almacenando** los datos en un búfer temporal en memoria para volver a leerlos. Por lo tanto, no **deberías** llamar a la operación `mark()` con un valor demasiado grande, ya que esto podría ocupar mucha memoria.

#### Omitiendo datos

Supongamos que tenemos una instancia de `InputStream` cuyos siguientes valores son TIGERS. **Considera** el siguiente fragmento de código:

```Java
System.out.print ((char)is.read()); // T
is.skip(2); // Omite I y G
is.read();  // Lee E, pero no lo muestra
System.out.print((char)is.read());  // R
System.out.print((char)is.read());  // S
```

Este código **imprime** `TRS` en tiempo de ejecución. **Omitimos** dos caracteres, `I` y `G`. También **leímos** `E` pero no lo usamos en ninguna parte, por lo que se comportó como llamar a `skip(1)`.

El parámetro de retorno de `skip()` nos **indica** cuántos valores **fueron** omitidos. Por ejemplo, si **estamos** cerca del final del flujo de E/S y **llamamos** a `skip(1000)`, el valor de retorno podría ser 20, lo que **indica** que se alcanzó el final del flujo de E/S después de omitir 20 valores. Usar el valor de retorno de `skip()` **es importante** si **necesitas** llevar un registro de dónde **estás** en un flujo de E/S y cuántos bytes **han sido** procesados.

#### Repasando las API de manipulación

La Tabla 14.10 **revisa** estas API relacionadas con la manipulación de los flujos de entrada de E/S. Si bien es posible que no **hayas usado** estas API en la práctica, **necesitas conocerlas** para el examen.

**TABLA 14.10** Métodos comunes de los flujos de E/S

| **Nombre del método** | **Descripción** |
|---|---|
| `boolean markSupported()` | Retorna `true` si la clase del flujo soporta `mark()` |
| `void mark(int readLimit)` | Marca la posición actual en el flujo |
| `void reset()` | Intenta restablecer el flujo a la posición de `mark()` |
| `long skip(long n)` | Lee y descarta el número especificado de caracteres |

### Descubriendo los atributos de los archivos

**Comenzamos** nuestra discusión presentando los métodos básicos para leer atributos de archivos (_attributes_). Estos métodos **son utilizables** dentro de cualquier sistema de archivos, si bien pueden tener un significado limitado en algunos sistemas de archivos.

#### Comprobando los enlaces simbólicos

Antes, **vimos** que la clase `Files` tiene métodos llamados `isDirectory()` e `isRegularFile()`, que son similares a los métodos `isDirectory()` e `isFile()` de `File`. Si bien el objeto `File` no **puede** decirte si una referencia es un enlace simbólico, el método `isSymbolicLink()` de `Files` sí **puede**.

**Es posible** que `isDirectory()` o `isRegularFile()` retornen `true` para un enlace simbólico, siempre que el enlace **resuelva** a un directorio o a un archivo regular, respectivamente. **Echemos** un vistazo a algo de código de ejemplo:

```Java
System.out.print(Files.isDirectory(Path.of("/canine/fur.jpg")));
System.out.print(Files.isSymbolicLink(Path.of("/canine/coyote")));
System.out.print(Files.isRegularFile(Path.of("/canine/types.txt")));
```

El primer ejemplo **imprime** `true` si `fur.jpg` es un directorio o un enlace simbólico a un directorio y `false` en caso contrario. El segundo ejemplo **imprime** `true` si `/canine/coyote` es un enlace simbólico, independientemente de si el archivo o directorio al que apunta **existe**. El tercer ejemplo **imprime** `true` si `types.txt` apunta a un archivo regular o a un enlace simbólico que apunta a un archivo regular.

#### Comprobando la accesibilidad de los archivos

En muchos sistemas de archivos, **es posible** establecer un atributo booleano en un archivo que lo marque como oculto, legible o ejecutable. La clase `Files` **incluye** métodos que exponen esta información: `isHidden()`, `isReadable()`, `isWriteable()` y `isExecutable()`.

Un archivo oculto normalmente no **puede** visualizarse al listar el contenido de un directorio. Los indicadores legible, escribible y ejecutable **son importantes** en sistemas de archivos donde el nombre del archivo **puede** visualizarse, pero el usuario puede no **tener** permiso para abrir el contenido del archivo, modificar el archivo o ejecutar el archivo como un programa, respectivamente.

**Aquí presentamos** un ejemplo de cada método:

```Java
System.out.print(Files.isHidden(Path.of("/walrus.txt")));
System.out.print(Files.isReadable(Path.of("/seal/baby.png")));
System.out.print(Files.isWritable(Path.of("dolphin.txt")));
System.out.print(Files.isExecutable(Path.of("whale.png")));
```

Si el archivo `walrus.txt` **existe** y está oculto dentro del sistema de archivos, el primer ejemplo **imprime** `true`. El segundo ejemplo **imprime** `true` si el archivo `baby.png` **existe** y su contenido es legible. El tercer ejemplo **imprime** `true` si el archivo `dolphin.txt` **puede** modificarse. Finalmente, el último ejemplo **imprime** `true` si el archivo **puede** ejecutarse dentro del sistema operativo. **Ten en cuenta** que la extensión del archivo no **determina** necesariamente si un archivo es ejecutable. Por ejemplo, un archivo de imagen que termina en `.png` podría estar marcado como ejecutable en algunos sistemas de archivos.

Con la excepción del método `isHidden()`, estos métodos no **declaran** ninguna excepción comprobada y retornan `false` si el archivo no **existe**.

#### Mejorando el acceso a los atributos

Hasta ahora, **hemos estado accediendo** a atributos individuales de archivo con múltiples llamadas a métodos. Si bien esto es funcionalmente correcto, a menudo **hay** un costo cada vez que se llama a uno de estos métodos. Dicho de manera simple, **es** mucho más eficiente pedirle al sistema de archivos todos los atributos de una sola vez que realizar múltiples idas y vueltas al sistema de archivos. Además, algunos atributos **son** específicos del sistema de archivos y no **pueden** generalizarse fácilmente para todos los sistemas de archivos.

NIO.2 **aborda** ambas preocupaciones al permitirte construir vistas para varios sistemas de archivos con una sola llamada a un método. Una vista **es** un grupo de atributos relacionados para un tipo de sistema de archivos en particular. Eso no **significa** que los métodos de atributos anteriores que acabamos de discutir no **tengan** usos. Si **necesitas** leer solo un atributo de un archivo o directorio, solicitar una vista **es** innecesario.

#### Entendiendo los tipos de atributos y vistas

NIO.2 **incluye** dos métodos para trabajar con atributos en una sola llamada a un método: un método de atributos de solo lectura y un método de vista actualizable. Para cada método, **necesitas** proporcionar un objeto de tipo de sistema de archivos, que **le dice** al método NIO.2 qué tipo de vista **estás** solicitando. Por vista actualizable, **queremos decir** que podemos tanto leer como escribir atributos con el mismo objeto. La Tabla 14.11 **enumera** los tipos de atributos y vistas comúnmente usados. Para el examen, solo **necesitas** conocer los tipos básicos de atributos de archivo. Las otras vistas **son** para gestionar información específica del sistema operativo.

**TABLA 14.11** Los tipos de atributos y vistas

| **Interfaz de atributos** | **Interfaz de vista** | **Descripción** |
|---|---|---|
| `BasicFileAttributes` | `BasicFileAttributeView` | Conjunto básico de atributos soportado por todos los sistemas de archivos |
| `DosFileAttributes` | `DosFileAttributeView` | Conjunto básico de atributos junto con los soportados por sistemas basados en DOS/Windows |
| `PosixFileAttributes` | `PosixFileAttributeView` | Conjunto básico de atributos junto con los soportados por sistemas POSIX, como Unix, Linux, Mac, etc. |

#### Recuperando los atributos

La clase `Files` **incluye** el siguiente método para leer atributos de una clase en capacidad de solo lectura:

```Java
public static <A extends BasicFileAttributes> A readAttributes(
   Path path,
   Class<A> type,
   LinkOption… options) throws IOException
```

**Aplicarlo** **requiere** especificar los parámetros `Path` y `BasicFileAttributes.class`.

```Java
var path = Path.of("/turtles/sea.txt");
BasicFileAttributes data = Files.readAttributes(path, BasicFileAttributes.class);

System.out.println("Is a directory? " + data.isDirectory());
System.out.println("Is a regular file? " + data.isRegularFile());
System.out.println("Is a symbolic link? " + data.isSymbolicLink());
System.out.println("Size (in bytes): " + data.size());
System.out.println("Last modified: " + data.lastModifiedTime());
```

La clase `BasicFileAttributes` **incluye** muchos valores con el mismo nombre que los métodos de atributos en la clase `Files`. La ventaja de usar este método, sin embargo, **es** que todos los atributos **son recuperados** de una sola vez en algunos sistemas operativos.

#### Modificando los atributos

El siguiente método de `Files` retorna una vista actualizable:

```Java
public static <V extends FileAttributeView> V
getFileAttributeView(
   Path path,
   Class<V> type,
   LinkOption… options)
```

**Podemos usar** la vista actualizable para incrementar el valor de fecha/hora de última modificación de un archivo en 10,000 milisegundos, o 10 segundos.

```Java
// Read file attributes
var path = Path.of("/turtles/sea.txt");
BasicFileAttributeView view = Files.getFileAttributeView(path, BasicFileAttributeView.class);
BasicFileAttributes attributes = view.readAttributes();

// Modify file last modified time
FileTime lastModifiedTime = FileTime.fromMillis(attributes.lastModifiedTime().toMillis() + 10_000);
view.setTimes(lastModifiedTime, null, null);
```

Después de que la vista actualizable **sea recuperada**, **necesitamos** llamar a `readAttributes()` en la vista para obtener los metadatos del archivo. A partir de ahí, **creamos** un nuevo valor `FileTime` y lo **establecemos** usando el método `setTimes()`:

```Java
// BasicFileAttributeView instance method
public void setTimes(FileTime lastModifiedTime, FileTime lastAccessTime, FileTime createTime)
```

Este método nos **permite** pasar `null` para cualquier valor de fecha/hora que no **queramos** modificar. En nuestro código de ejemplo, solo la fecha/hora de última modificación **cambia**.

> **Nota:** No todos los atributos de archivo **pueden** modificarse con una vista. Por ejemplo, no **puedes** establecer una propiedad que cambie un archivo a un directorio. Del mismo modo, no **puedes** cambiar el tamaño del objeto sin modificar su contenido.

### Recorriendo un árbol de directorios

Si bien el método `Files.list()` **es** útil, recorre el contenido de un solo directorio. ¿Y si **queremos** visitar todas las rutas dentro de un árbol de directorios? Antes de continuar, **necesitamos** revisar algunos conceptos básicos sobre sistemas de archivos. **Recuerda** que un directorio **está organizado** de manera jerárquica. Por ejemplo, un directorio puede contener archivos y otros directorios, que a su vez pueden contener otros archivos y directorios. Cada registro en un sistema de archivos tiene exactamente un padre, con la excepción del directorio raíz, que **se sitúa** en la cima de todo.

Un sistema de archivos comúnmente **se visualiza** como un árbol con un único nodo raíz y muchas ramas y hojas. En este modelo, un directorio **es** una rama o un nodo interno, y un archivo **es** un nodo hoja.

Una tarea común en un sistema de archivos **es** iterar sobre los descendientes de una ruta, ya sea registrando información sobre ellos o, más comúnmente, filtrándolos para un conjunto específico de archivos. Por ejemplo, **puedes** querer buscar en una carpeta e imprimir una lista de todos los archivos `.java`. Además, los sistemas de archivos almacenan los registros de archivos de manera jerárquica. En términos generales, si **quieres** buscar un archivo, **tienes** que empezar por un directorio padre, leer sus elementos hijos, luego leer los hijos de estos, y así sucesivamente.

Recorrer un directorio, también denominado caminar por un árbol de directorios (_walking a directory tree_), **es** el proceso por el que **empiezas** en un directorio padre e **iteras** sobre todos sus descendientes hasta que se cumple alguna condición o no hay más elementos sobre los que iterar. Por ejemplo, si **estamos** buscando un archivo único, **podemos** terminar la búsqueda cuando el archivo **sea encontrado** o cuando **hemos revisado** todos los archivos y no **hemos** dado con nada. La ruta inicial usualmente **es** un directorio en particular; después de todo, **sería** consumir tiempo buscar en todo el sistema de archivos en cada solicitud.

#### Seleccionando una estrategia de búsqueda

Dos estrategias comunes **están asociadas** con caminar por un árbol de directorios: una búsqueda de profundidad primero (_depth-first search_) y una búsqueda de amplitud primero (_breadth-first search_). Una búsqueda de profundidad primero **recorre** la estructura desde la raíz hasta una hoja arbitraria y luego **navega** de regreso hacia la raíz, recorriendo completamente cualquier ruta que **omitiera** por el camino. La profundidad de búsqueda **es** la distancia desde la raíz hasta el nodo actual. Para prevenir búsquedas infinitas, Java **incluye** una profundidad de búsqueda que **se usa** para limitar cuántos niveles (o saltos) desde la raíz **se le permite** ir a la búsqueda.

Alternativamente, una búsqueda de amplitud primero **empieza** en la raíz y **procesa** todos los elementos de cada profundidad en particular antes de proceder al siguiente nivel de profundidad. Los resultados **están ordenados** por profundidad, con todos los nodos en profundidad 1 leídos antes que todos los nodos en profundidad 2, y así sucesivamente. Si bien una búsqueda de amplitud primero **tiende** a ser equilibrada y predecible, también **requiere** más memoria ya que **se debe** mantener una lista de los nodos visitados.

Para el examen, no **tienes** que entender los detalles de cada estrategia de búsqueda que Java **emplea**; solo **necesitas** ser consciente de que los métodos de la Stream API (_stream_) de NIO.2 **usan** búsqueda de profundidad primero con un límite de profundidad, que **puede** cambiarse opcionalmente.

#### Recorriendo un directorio

**Basta** de información de fondo; **pasemos** a más métodos de la Stream API. La clase `Files` **incluye** dos métodos para caminar por el árbol de directorios usando una búsqueda de profundidad primero.

```Java
public static Stream<Path> walk(Path start, FileVisitOption… options) throws IOException

public static Stream<Path> walk(Path start, int maxDepth, FileVisitOption… options) throws IOException
```

Al igual que nuestros otros métodos de stream, `walk()` **usa** evaluación perezosa (_lazy evaluation_) y **evalúa** un `Path` solo cuando **llega** a él. Esto **significa** que incluso si el árbol de directorios **incluye** cientos o miles de archivos, la memoria requerida para procesar un árbol de directorios **es** baja. El primer método `walk()` **depende** de una profundidad máxima predeterminada de `Integer.MAX_VALUE`, mientras que la versión sobrecargada **permite** al usuario establecer una profundidad máxima. Esto **es** útil en casos donde el sistema de archivos **puede ser** grande y **sabemos** que la información que **estamos** buscando está cerca de la raíz.

En lugar de solo imprimir el contenido de un árbol de directorios, **podemos** hacer algo más interesante. El siguiente método `getPathSize()` **recorre** un árbol de directorios y **retorna** el tamaño total de todos los archivos del directorio:

```Java
private long getSize(Path p) {
   try {
      return Files.size(p);
   } catch (IOException e) {
      throw new UncheckedIOException(e);
   }
}

public long getPathSize(Path source) throws IOException {
   try (var s = Files.walk(source)) {
      return s.parallel()
            .filter(p -> !Files.isDirectory(p))
            .mapToLong(this::getSize)
            .sum();
   }
}
```

El método auxiliar `getSize()` **es necesario** porque `Files.size()` **declara** `IOException`, y **preferiríamos** no colocar un bloque try/catch dentro de una expresión lambda. En su lugar, **lo envolvemos** en la clase de excepción no comprobada `UncheckedIOException`. **Podemos** imprimir los datos usando el método `format()`:

```Java
var size = getPathSize(Path.of("/fox/data"));
System.out.format("Total Size: %.2f megabytes", (size/1000000.0));
```

Dependiendo del directorio en el que **ejecutes** esto, **imprimirá** algo como esto:

```
Total Size: 15.30 megabytes
```

#### Aplicando un límite de profundidad

Digamos que nuestro árbol de directorios **es** bastante profundo, así que **aplicamos** un límite de profundidad cambiando una línea de código en nuestro método `getPathSize()`.

```Java
  try (var s = Files.walk(source, 5)) {
```

Esta nueva versión **busca** archivos solo dentro de cinco pasos desde el nodo inicial. Un valor de profundidad 0 **indica** la ruta actual en sí. Dado que el método **calcula** valores solo en archivos, **tendrías** que establecer un límite de profundidad de al menos 1 para obtener un resultado distinto de cero cuando este método **se aplica** a un árbol de directorios.

#### Evitando los caminos circulares

Muchos de nuestros métodos NIO.2 anteriores **recorren** enlaces simbólicos de forma predeterminada, con `NOFOLLOW_LINKS` **usado** para desactivar este comportamiento. El método `walk()` **es** diferente en que no **sigue** enlaces simbólicos de forma predeterminada y **requiere** que la opción `FOLLOW_LINKS` **esté** habilitada. **Podemos alterar** nuestro método `getPathSize()` para habilitar el seguimiento de enlaces simbólicos agregando el `FileVisitOption`:

```Java
  try (var s = Files.walk(source, FileVisitOption.FOLLOW_LINKS)) {
```

Al recorrer un árbol de directorios, tu programa **debe tener** cuidado con los enlaces simbólicos, si están habilitados. Por ejemplo, si nuestro proceso **se encuentra** con un enlace simbólico que apunta al directorio raíz del sistema de archivos, ¡todos los archivos del sistema **serán** buscados!

Aún peor, un enlace simbólico **podría** conducir a un ciclo en el que una ruta **sea visitada** repetidamente. Un ciclo **es** una dependencia circular infinita en la que una entrada en un árbol de directorios apunta a uno de sus directorios ancestros. Digamos que **tenemos** un árbol de directorios como se muestra en la siguiente imagen, con el enlace simbólico `/birds/robin/allBirds` que apunta a `/birds`.

![[Sistema de archivos con ciclo.svg]]

¿Qué **sucede** si **intentamos** recorrer este árbol y seguir todos los enlaces simbólicos, empezando por `/birds/robin`? La Tabla 14.12 **muestra** las rutas alcanzadas después de recorrer una profundidad de 3. Para simplificar, **recorremos** el árbol en un orden de amplitud, si bien un ciclo **se produce** independientemente de la estrategia de búsqueda utilizada.

**TABLA 14.12** Recorrido de un directorio con un ciclo usando búsqueda de amplitud

| **Profundidad** | **Ruta alcanzada** |
|---|---|
| 0 | `/birds/robin` |
| 1 | `/birds/robin/pictures` |
| 1 | `/birds/robin/allBirds` ➢ `/birds` |
| 2 | `/birds/robin/pictures/nest.png` |
| 2 | `/birds/robin/pictures/wings.gif` |
| 2 | `/birds/robin/allBirds/robin` ➢ `/birds/robin` |
| 3 | `/birds/robin/allBirds/robin/pictures` ➢ `/birds/robin/pictures` |
| 3 | `/birds/robin/allBirds/robin/allBirds` ➢ `/birds` |

Después de recorrer una distancia de 1 desde el inicio, **nos encontramos** con el enlace simbólico `/birds/robin/allBirds` y **volvemos** a la parte superior del árbol de directorios `/birds`. ¡Eso **está** bien porque no **hemos visitado** `/birds` todavía, así que aún no **hay** ningún ciclo!

Desafortunadamente, en la profundidad 2, **nos encontramos** con un ciclo. **Ya hemos visitado** el directorio `/birds/robin` en nuestro primer paso, y ahora **nos encontramos** con él de nuevo. Si el proceso **continúa**, **estaremos** condenados a visitar el directorio una y otra vez.

**Ten en cuenta** que cuando se usa la opción `FOLLOW_LINKS`, el método `walk()` **rastreará** todas las rutas que **ha visitado**, lanzando una `FileSystemLoopException` si una ruta **es visitada** dos veces.

#### Buscando en un directorio

En el ejemplo anterior, **aplicamos** un filtro al objeto `Stream<Path>` para filtrar los resultados, si bien hay un método más conveniente.

```Java
public static Stream<Path> find(Path start, int maxDepth, BiPredicate<Path, BasicFileAttributes> matcher, FileVisitOption… options) throws IOException
```

El método `find()` **se comporta** de manera similar al método `walk()`, excepto que **toma** un `BiPredicate` para filtrar los datos. También **requiere** que **se establezca** un límite de profundidad. Al igual que `walk()`, `find()` también **soporta** la opción `FOLLOW_LINK`.

Los dos parámetros del `BiPredicate` **son** un objeto `Path` y un objeto `BasicFileAttributes`, que **viste** antes en el capítulo. De esta manera, Java **recupera** automáticamente la información básica del archivo por ti, **permitiéndote** escribir expresiones lambda complejas que **tienen** acceso directo a este objeto. **Ilustramos** esto con el siguiente ejemplo:

```Java
var path = Path.of("/bigcats");
long minSize = 1_000;
try (var s = Files.find(path, 10,
      (p, a) -> a.isRegularFile()
         && p.toString().endsWith(".java")
         && a.size() > minSize)) {
   s.forEach(System.out::println);
}
```

Este ejemplo **busca** en un árbol de directorios e **imprime** todos los archivos `.java` con un tamaño de al menos 1,000 bytes, usando un límite de profundidad de 10. Si bien **podríamos** haber logrado esto usando el método `walk()` junto con una llamada a `readAttributes()`, esta implementación **es** mucho más corta y conveniente de lo que esos habrían sido. Tampoco **tenemos** que preocuparnos por que algún método dentro de la expresión lambda **declare** una excepción comprobada, como **vimos** en el ejemplo `getPathSize()`.

> **Usando `DirectoryStream`**
>
> Una forma más antigua de obtener el contenido de un directorio **es** con `DirectoryStream`. Lo siguiente **obtiene** todos los archivos de un directorio que terminan en `.txt` y `.java`.
>
> ```Java
> try (DirectoryStream<Path> dirStream = Files
>       .newDirectoryStream(path, "*.{txt,java}")) {
>    for (Path entry: dirStream)
>       System.out.println(entry);
> }
> ```
>
> **Es mejor** usar `Files.find()` en código nuevo, pero podrías ver cualquiera de los dos enfoques en el examen.
