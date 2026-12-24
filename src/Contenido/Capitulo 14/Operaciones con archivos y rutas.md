Ahora que **sabemos** cómo crear objetos `File` y `Path`, **podemos empezar** a usarlos para hacer cosas útiles. En esta sección, **exploramos** la funcionalidad disponible que involucra directorios.

### Usando funcionalidad compartida

Muchas operaciones **se pueden realizar** usando tanto las bibliotecas E/S (_I/O_) como NIO.2. **Presentamos** muchas API comunes en la Tabla 14.2 y la Tabla 14.3. Aunque estas tablas **parezcan** tener muchos métodos que aprender, muchos de ellos **son** autoexplicativos. **Puedes ignorar** los parámetros vararg por ahora; **los explicamos** más adelante en el capítulo.

**TABLA 14.2** Operaciones comunes de `File` y `Path`

| **Descripción** | **Método de instancia `File` (E/S)** | **Método de instancia `Path` (NIO.2)** |
|---|---|---|
| Obtiene el nombre del archivo/directorio | `getName()` | `getFileName()` |
| Obtiene el directorio padre o `null` si no existe | `getParent()` | `getParent()` |
| Comprueba si la ruta del archivo/directorio es absoluta | `isAbsolute()` | `isAbsolute()` |
| Obtiene la ruta absoluta del archivo/directorio | `getAbsolutePath()` | `toAbsolutePath()` |

**TABLA 14.3** Operaciones comunes de `File` y `Files`

| **Descripción** | **Método de instancia `File` (E/S)** | **Método estático `Files` (NIO.2)** |
|---|---|---|
| Elimina el archivo/directorio | `delete()` | `deleteIfExists(Path p) throws IOException` |
| Comprueba si existe el archivo/directorio | `exists()` | `exists(Path p, LinkOption… o)` |
| Comprueba si el recurso es un directorio | `isDirectory()` | `isDirectory(Path p, LinkOption… o)` |
| Comprueba si el recurso es un archivo | `isFile()` | `isRegularFile(Path p, LinkOption… o)` |
| Devuelve la hora en que el archivo fue modificado por última vez | `lastModified()` | `getLastModifiedTime(Path p, LinkOption… o) throws IOException` |
| Obtiene el número de bytes del archivo | `length()` | `size(Path p) throws IOException` |
| Lista el contenido del directorio | `listFiles()` | `list(Path p) throws IOException` |
| Crea un directorio | `mkdir()` | `createDirectory(Path p, FileAttribute… a) throws IOException` |
| Crea un directorio incluyendo cualquier directorio padre inexistente | `mkdirs()` | `createDirectories(Path p, FileAttribute… a) throws IOException` |
| Renombra el archivo/directorio | `renameTo(File dest)` | `move(Path src, Path dest, CopyOption… o) throws IOException` |

> **Nota:** `java.io.File` **es** la clase de E/S, mientras que `Files` **es** una clase auxiliar de NIO.2. `Files` **opera** con instancias de `Path`, no con instancias de `java.io.File`. **Sabemos** que esto **es** confuso, ¡pero **provienen** de API completamente diferentes!

Ahora **intentemos** usar algunas de estas API. El siguiente **es** un programa de muestra que usa solo API heredadas de E/S. Dada una ruta (_path_) de archivo, **muestra** información sobre el archivo o el directorio, como si **existe**, qué archivos **contiene** dentro de él, y así sucesivamente:

```Java
11: public void io(File file) {
12:    if (file.exists()) {
13:       System.out.println("Absolute Path: " + file.getAbsolutePath());
14:       System.out.println("Is Directory: " + file.isDirectory());
15:       System.out.println("Parent Path: " + file.getParent());
16:       if (file.isFile()) {
17:          System.out.println("Size: " + file.length());
18:          System.out.println("Last Modified: " + file.lastModified());
19:       } else {
20:          for (File subfile : file.listFiles()) {
21:             System.out.println(" " + subfile.getName());
22:       } } } }
```

Si la ruta proporcionada **apunta** a un archivo válido, el programa **muestra** algo similar a lo siguiente gracias a la sentencia `if` de la línea 16:

```
Absolute Path: C:\data\zoo.txt
Is Directory: false
Parent Path: C:\data
Size: 12382
Last Modified: 1650610000000
```

Por último, si la ruta proporcionada **apunta** a un directorio válido, como `C:\data`, el programa **muestra** algo similar a lo siguiente, gracias al bloque `else`:

```
Absolute Path: C:\data
Is Directory: true
Parent Path: C:\
   employees.txt
   zoo.txt
   zoo-backup.txt
```

En estos ejemplos, **puedes ver** que la salida de un programa basado en E/S **depende** por completo de los directorios y archivos disponibles en tiempo de ejecución en el sistema de archivos subyacente.

En el examen, **puedes encontrar** rutas que parecen archivos pero **son** directorios o viceversa. Por ejemplo, `/data/zoo.txt` podría ser un archivo o un directorio, aunque tenga una extensión de archivo. **No asumas** que es una cosa u otra a menos que la pregunta **te lo diga**.

> **Nota:** En el ejemplo anterior, **usamos** dos barras invertidas (`\\`) en la cadena de la ruta, como `C:\\data\\zoo.txt`. Cuando el compilador **encuentra** un `\\` dentro de una expresión de cadena, **lo interpreta** como un único valor `\`.

Ahora, **escribamos** ese mismo programa usando solo NIO.2 y **veamos** en qué **se** diferencia:

```Java
26: public void nio(Path path) throws IOException {
27:    if (Files.exists(path)) {
28:       System.out.println("Absolute Path: " + path.toAbsolutePath());
29:       System.out.println("Is Directory: " + Files.isDirectory(path));
30:       System.out.println("Parent Path: " + path.getParent());
31:       if (Files.isRegularFile(path)) {
32:          System.out.println("Size: " + Files.size(path));
33:          System.out.println("Last Modified: " + Files.getLastModifiedTime(path));
34:         
35:       } else {
36:          try (Stream<Path> stream = Files.list(path)) {
37:             stream.forEach(p -> System.out.println(" " + p.getFileName()));
38:       } } } }               
```

La mayor parte de este ejemplo **es** equivalente y **reemplaza** las llamadas a métodos de E/S de las tablas anteriores con las versiones de NIO.2. Sin embargo, **hay** diferencias clave. En primer lugar, la línea 26 declara una **excepción verificada** (_checked exception_). En NIO.2 **lanzan** `IOException` más API de lo que lo hacían las API de E/S. En este caso, `Files.size()`, `Files.getLastModifiedTime()` y `Files.list()` **lanzan** una `IOException`.

En segundo lugar, las líneas 36–38 **usan** un _stream_ (`Stream`) y una lambda en lugar de un bucle. Dado que los streams **usan** **evaluación perezosa** (_lazy evaluation_), esto **significa** que el método **cargará** cada elemento de la ruta según sea necesario, en lugar del directorio completo de una sola vez.

> **Cerrando el _stream_**
>
> **¿Te fijaste** de que en el último fragmento de código **pusimos** nuestro objeto `Stream` dentro de un try-with-resources? Los métodos basados en streams de NIO.2 **abren** una conexión con el sistema de archivos que debe cerrarse correctamente; de lo contrario, **podría producirse** una fuga de recursos. Una fuga de recursos dentro del sistema de archivos **significa** que la ruta podría quedar bloqueada para su modificación mucho después de que el proceso que la usó haya terminado.
>
> Si **asumiste** que la operación terminal de un stream **cerraría** automáticamente los recursos del archivo subyacente, **estarías** equivocado. **Hubo** mucho debate sobre este comportamiento cuando se presentó por primera vez; en resumen, **se impuso** exigir a los desarrolladores que cierren el stream.
>
> Por otro lado, no todos los streams **necesitan** cerrarse: solo aquellos que abren recursos, como los que se encuentran en NIO.2. Por ejemplo, no **necesitaste** cerrar ninguno de los streams con los que **trabajaste** en el Capítulo 10, "Streams".
>
> Por último, el examen no **cierra** siempre correctamente los recursos de NIO.2. Para coincidir con el examen, a veces **omitimos** cerrar recursos de NIO.2 en preguntas de repaso y práctica. **Usa** siempre sentencias try-with-resources con estos métodos de NIO.2 en tu propio código.

Por el resto de esta sección, **discutimos** solo los métodos de NIO.2, porque **son** más importantes. También **hay** más que saber sobre ellos, y es más probable que **aparezcan** en el examen.

### Manejando métodos que declaran `IOException`

Muchos de los métodos presentados en este capítulo **declaran** `IOException`. Las causas comunes de que un método lance esta excepción **incluyen** lo siguiente:

- Pérdida de comunicación con el sistema de archivos subyacente.
- El archivo o directorio existe pero no se puede acceder o modificar.
- El archivo existe pero no se puede sobrescribir.
- Se requiere un archivo o directorio pero no existe.

Los métodos que acceden o cambian archivos y directorios, como los de la clase `Files`, **declaran** a menudo `IOException`. **Hay** excepciones a esta regla, como **veremos**. Por ejemplo, el método `Files.exists()` no declara `IOException`. Si **lanzara** una excepción cuando el archivo no existe, ¡nunca **podría** devolver `false`! Como regla general, si un método de NIO.2 declara una `IOException`, normalmente **requiere** que las rutas sobre las que opera existan.

### Proporcionando parámetros opcionales de NIO.2

Muchos de los métodos de NIO.2 de este capítulo **incluyen** un vararg que recibe una lista opcional de valores. La Tabla 14.4 **presenta** los argumentos con los que **debes** estar familiarizado para el examen.

**TABLA 14.4** Argumentos comunes de los métodos de NIO.2

| **Tipo de enum** | **Interfaz heredada** | **Valor del enum** | **Detalles** |
|---|---|---|---|
| `LinkOption` | `CopyOption`<br>`OpenOption` | `NOFOLLOW_LINKS` | No seguir los enlaces simbólicos. |
| `StandardCopyOption` | `CopyOption` | `ATOMIC_MOVE` | Mover el archivo como operación atómica del sistema de archivos. |
| `StandardCopyOption` | `CopyOption` | `COPY_ATTRIBUTES` | Copiar los atributos existentes al archivo nuevo. |
| `StandardCopyOption` | `CopyOption` | `REPLACE_EXISTING` | Sobrescribir el archivo si ya existe. |
| `StandardOpenOption` | `OpenOption` | `APPEND` | Si el archivo ya está abierto para escritura, agregar al final. |
| `StandardOpenOption` | `OpenOption` | `CREATE` | Crear un archivo nuevo si no existe. |
| `StandardOpenOption` | `OpenOption` | `CREATE_NEW` | Crear un archivo nuevo solo si no existe; fallar de lo contrario. |
| `StandardOpenOption` | `OpenOption` | `READ` | Abrir para acceso de lectura. |
| `StandardOpenOption` | `OpenOption` | `TRUNCATE_EXISTING` | Si el archivo ya está abierto para escritura, borrar el archivo y agregar al principio. |
| `StandardOpenOption` | `OpenOption` | `WRITE` | Abrir para acceso de escritura. |
| `FileVisitOption` | N/A | `FOLLOW_LINKS` | Seguir los enlaces simbólicos. |

Con las excepciones de `Files.copy()` y `Files.move()`, **no discutiremos** estos parámetros vararg cada vez que **presentemos** un método. Su comportamiento, sin embargo, **debería** ser sencillo. Por ejemplo, ¿**puedes** deducir qué **hace** la siguiente llamada a `Files.exists()` con `LinkOption` en el siguiente fragmento de código?

```Java
Path path = Path.of("schedule.xml");
boolean exists = Files.exists(path, LinkOption.NOFOLLOW_LINKS);
```

`Files.exists()` simplemente **comprueba** si un archivo existe. Pero si el parámetro es un **enlace simbólico** (_symbolic link_), el método **comprueba** en su lugar si existe el destino del enlace simbólico. Proporcionar `LinkOption.NOFOLLOW_LINKS` **significa** que el comportamiento predeterminado **se sobrescribirá**, y el método **comprobará** si existe el propio enlace simbólico.

**Ten en cuenta** que algunos de los enums de la Tabla 14.4 **heredan** una interfaz. Esto **significa** que algunos métodos **aceptan** una variedad de tipos de enum. Por ejemplo, el método `Files.move()` **recibe** un vararg `CopyOption` para que **pueda** recibir enums de diferentes tipos, y con el tiempo **se pueden añadir** más opciones.

```Java
void move(Path source, Path target) throws IOException {
   Files.move(source, target,
      LinkOption.NOFOLLOW_LINKS,
      StandardCopyOption.ATOMIC_MOVE);
}
```

### Interactuando con rutas NIO.2

Al igual que los valores `String`, las instancias de `Path` **son** inmutables. En el siguiente ejemplo, la operación `Path` de la segunda línea **se pierde** ya que `p` es inmutable:

```Java
Path p = Path.of("whale");
p.resolve("krill");
System.out.println(p); // whale
```

Muchos de los métodos disponibles en la interfaz `Path` **transforman** el valor de la ruta de alguna manera y **devuelven** un nuevo objeto `Path`, lo que **permite** encadenar los métodos. **Demostramos** el encadenamiento en el siguiente ejemplo, cuyos detalles **discutimos** en esta sección del capítulo:

```Java
Path.of("/zoo/../home").getParent().normalize().toAbsolutePath();
```

#### Viendo la ruta

La interfaz `Path` **contiene** tres métodos para obtener información básica sobre la representación de la ruta. El método `toString()` **devuelve** una representación `String` de la ruta completa. De hecho, **es** el único método de la interfaz `Path` que devuelve un `String`. Muchos de los otros métodos de la interfaz `Path` **devuelven** instancias de `Path`.

Los métodos `getNameCount()` y `getName()` **se usan** a menudo juntos para obtener el número de elementos de la ruta y una referencia a cada elemento, respectivamente. Estos dos métodos **no incluyen** el directorio raíz como parte de la ruta.

```Java
Path path = Path.of("/land/hippo/harry.happy");
System.out.println("The Path is: " + path);
for(int i=0; i<path.getNameCount(); i++)
   System.out.println("   Element " + i + " is: " + path.getName(i));
```

**Observa** que no **llamamos** a `toString()` explícitamente en la segunda línea. **Recuerda**, Java **llama** a `toString()` en cualquier `Object` como parte de la concatenación de cadenas. **Usamos** esta característica en todos los ejemplos de este capítulo. El código **imprime** lo siguiente:

```
The Path is: /land/hippo/harry.happy
   Element 0 is: land
   Element 1 is: hippo
   Element 2 is: harry.happy
```

Aunque esta **es** una ruta absoluta, el elemento raíz **no se incluye** en la lista de nombres. Como **dijimos**, estos métodos **no consideran** la parte raíz de la ruta.

```Java
var p = Path.of("/");
System.out.print(p.getNameCount()); // 0
System.out.print(p.getName(0));     // IllegalArgumentException
```

**Observa** que si **intentas** llamar a `getName()` con un índice inválido, **lanzará** una excepción en tiempo de ejecución.

> **Nota:** Nuestros ejemplos **imprimen** `/` como el carácter de separación de archivos debido al sistema que **estamos usando**. Tu salida real **puede variar** a lo largo de este capítulo.

#### Creando parte de la ruta

La interfaz `Path` **incluye** el método `subpath()` para seleccionar porciones de una ruta. **Recibe** dos parámetros: un `beginIndex` inclusivo y un `endIndex` exclusivo. Esto **debería** sonarte familiar, ya que así **funciona** el método `substring()` de `String`, como **viste** en el Capítulo 4, "APIs Principales".

El siguiente fragmento de código **muestra** cómo **funciona** `subpath()`. También **imprimimos** los elementos del `Path` usando `getName()` para que **puedas ver** cómo **se usan** los índices.

```Java
var p = Path.of("/mammal/omnivore/raccoon.image");
System.out.println("Path is: " + p);
for (int i = 0; i < p.getNameCount(); i++) {
   System.out.println("   Element " + i + " is: " + p.getName(i));
}
System.out.println();
System.out.println("subpath(0,3): " + p.subpath(0, 3));
System.out.println("subpath(1,2): " + p.subpath(1, 2));
System.out.println("subpath(1,3): " + p.subpath(1, 3));
```

La salida de este fragmento de código **es** la siguiente:

```
Path is: /mammal/omnivore/raccoon.image
   Element 0 is: mammal
   Element 1 is: omnivore
   Element 2 is: raccoon.image

subpath(0,3): mammal/omnivore/raccoon.image
subpath(1,2): omnivore
subpath(1,3): omnivore/raccoon.image
```

Al igual que `getNameCount()` y `getName()`, `subpath()` **es** de índice cero y **no incluye** la raíz. También al igual que `getName()`, `subpath()` **lanza** una excepción si se proporcionan índices inválidos.

```Java
var q = p.subpath(0, 4); // IllegalArgumentException
var x = p.subpath(1, 1); // IllegalArgumentException
```

El primer ejemplo **lanza** una excepción en tiempo de ejecución, ya que el valor de índice máximo permitido **es** 3. El segundo ejemplo **lanza** una excepción porque los índices inicial y final **son** iguales, lo que **conduce** a un valor de ruta vacío.

#### Accediendo a los elementos de la ruta

La interfaz `Path` **contiene** numerosos métodos para obtener elementos particulares de un `Path`, devueltos como objetos `Path` en sí mismos. El método `getFileName()` **devuelve** el elemento `Path` del archivo o directorio actual, mientras que `getParent()` **devuelve** la ruta completa del directorio que lo contiene. El método `getParent()` **devuelve** `null` si se opera sobre la ruta raíz o en la parte superior de una ruta relativa. El método `getRoot()` **devuelve** el elemento raíz del archivo dentro del sistema de archivos, o `null` si la ruta es relativa.

**Considera** el siguiente método, que **imprime** varios elementos `Path`:

```Java
public void printPathInformation(Path path) {
   System.out.println("Filename is: " + path.getFileName());
   System.out.println("   Root is: " + path.getRoot());
   Path currentParent = path;
   while((currentParent = currentParent.getParent()) != null)
      System.out.println("    Current parent is: " + currentParent);
   System.out.println();
}
```

El bucle `while` en el método `printPathInformation()` **continúa** hasta que `getParent()` **devuelve** `null`. **Aplicamos** este método a las siguientes tres rutas:

```Java
printPathInformation(Path.of("zoo"));
printPathInformation(Path.of("/zoo/armadillo/shells.txt"));
printPathInformation(Path.of("./armadillo/../shells.txt"));
```

Esta aplicación de muestra **produce** la siguiente salida:

```
Filename is: zoo
   Root is: null

Filename is: shells.txt
   Root is: /
   Current parent is: /zoo/armadillo
   Current parent is: /zoo
   Current parent is: /

Filename is: shells.txt
   Root is: null
   Current parent is: ./armadillo/..
   Current parent is: ./armadillo
   Current parent is: .
```

Al **revisar** la salida de muestra, **puedes ver** la diferencia en el comportamiento de `getRoot()` en rutas absolutas y relativas. Como **puedes ver** en el primer y el último ejemplo, el método `getParent()` **no atraviesa** rutas relativas fuera del directorio de trabajo actual.

También **ves** que estos métodos **no resuelven** los símbolos de ruta y **los tratan** como una parte distinta de la ruta. Si bien la mayoría de los métodos de esta parte del capítulo **tratan** los símbolos de ruta como parte de la ruta, **presentaremos** en breve uno que **limpia** los símbolos de ruta.

#### Resolviendo rutas

Supón que **quieres** concatenar rutas de manera similar a como **concatenamos** cadenas. El método `resolve()` **proporciona** versiones sobrecargadas que te **permiten** pasar un parámetro `Path` o `String`. El objeto sobre el que **se invoca** el método `resolve()` **se convierte** en la base del nuevo objeto `Path`, y el argumento de entrada **se agrega** a la `Path`. **Veamos** qué **pasa** si **aplicamos** `resolve()` a una ruta absoluta y una ruta relativa:

```Java
Path path1 = Path.of("/cats/../panther");
Path path2 = Path.of("food");
System.out.println(path1.resolve(path2));
```

El fragmento de código **genera** la salida siguiente:

```
/cats/../panther/food
```

Al igual que los demás métodos que **hemos visto**, `resolve()` **no limpia** los símbolos de ruta. En este ejemplo, el argumento de entrada del método `resolve()` **era** una ruta relativa, pero ¿y si **hubiera sido** una ruta absoluta?

```Java
Path path3 = Path.of("/turkey/food");
System.out.println(path3.resolve("/tiger/cage"));
```

Dado que el parámetro de entrada **es** una ruta absoluta, la salida **sería** la siguiente:

```
/tiger/cage
```

Para el examen, **debes** tener en cuenta mezclar rutas absolutas y relativas con el método `resolve()`. Si se proporciona una ruta absoluta como entrada al método, ese **es** el valor devuelto. Dicho de forma sencilla, **no puedes** combinar dos rutas absolutas usando `resolve()`.

> **Consejo:** En el examen, cuando **veas** `resolve()`, **piensa** en concatenación.

#### Relativizando una ruta

La interfaz `Path` **incluye** el método `relativize()` para construir la ruta relativa de un `Path` a otro, usando a menudo símbolos de ruta. ¿**Qué crees** que **imprimirán** los siguientes ejemplos?

```Java
var path1 = Path.of("fish.txt");
var path2 = Path.of("friendly/birds.txt");
System.out.println(path1.relativize(path2));
System.out.println(path2.relativize(path1));
```

Los ejemplos **imprimen** lo siguiente:

```
../friendly/birds.txt
../../fish.txt
```

La idea **es** la siguiente: si **estás** apuntando a una ruta en el sistema de archivos, ¿qué pasos **necesitarías** dar para llegar a la otra ruta? Por ejemplo, para llegar a `fish.txt` desde `friendly/birds.txt`, **necesitas** subir dos niveles (el propio archivo **cuenta** como un nivel) y luego seleccionar `fish.txt`.

Si ambos valores de ruta **son** relativos, el método `relativize()` **calcula** las rutas como si **estuvieran** en el mismo directorio de trabajo actual. Alternativamente, si ambos valores de ruta **son** absolutos, el método **calcula** la ruta relativa de una ubicación absoluta a otra, independientemente del directorio de trabajo actual. El siguiente ejemplo **demuestra** esta propiedad al ejecutarse en una computadora con Windows:

```Java
var path3 = Path.of("E:\\habitat");
var path4 = Path.of("E:\\sanctuary\\raven\\poe.txt");
System.out.println(path3.relativize(path4));
System.out.println(path4.relativize(path3));
```

Este fragmento de código **produce** la siguiente salida:

```
..\sanctuary\raven\poe.txt
..\..\..\habitat
```

El método `relativize()` **requiere** que ambas rutas **sean** absolutas o relativas y **lanza** una excepción si los tipos **están** mezclados.

```Java
var path1 = Path.of("/primate/chimpanzee");
var path2 = Path.of("bananas.txt");
path1.relativize(path2); // IllegalArgumentException
```

En sistemas basados en Windows, también **requiere** que, si **se usan** rutas absolutas, ambas rutas **tengan** el mismo directorio raíz o la misma letra de unidad. Por ejemplo, lo siguiente también **lanzaría** una `IllegalArgumentException` en un sistema basado en Windows:

```Java
var path3 = Path.of("C:\\primate\\chimpanzee");
var path4 = Path.of("D:\\storage\\bananas.txt");
path3.relativize(path4); // IllegalArgumentException
```

#### Normalizando una ruta

Hasta ahora, **hemos presentado** varios ejemplos que **incluían** símbolos de ruta innecesarios. Afortunadamente, Java **proporciona** el método `normalize()` para eliminar redundancias innecesarias en una ruta.

**Recuerda**, el símbolo de ruta `..` **se refiere** al directorio padre, mientras que el símbolo de ruta `.` **se refiere** al directorio actual. **Podemos aplicar** `normalize()` a algunas de nuestras rutas anteriores.

```Java
var p1 = Path.of("./armadillo/../shells.txt");
System.out.println(p1.normalize()); // shells.txt

var p2 = Path.of("/cats/../panther/food");
System.out.println(p2.normalize()); // /panther/food

var p3 = Path.of("../../fish.txt");
System.out.println(p3.normalize()); // ../../fish.txt
```

Los dos primeros ejemplos **aplican** los símbolos de ruta para **eliminar** las redundancias, pero ¿qué **pasa** con el último? Ese **es** lo más simplificado que **puede** ser. El método `normalize()` **no elimina** todos los símbolos de ruta, solo aquellos que **pueden** reducirse.

El método `normalize()` también nos **permite** comparar rutas equivalentes. **Considera** el siguiente ejemplo:

```Java
var p1 = Path.of("/pony/../weather.txt");
var p2 = Path.of("/weather.txt");
System.out.println(p1.equals(p2));                         // false
System.out.println(p1.normalize().equals(p2.normalize())); // true
```

El método `equals()` **devuelve** `true` si dos rutas **representan** el mismo valor. En la primera comparación, los valores de ruta **son** diferentes. En la segunda comparación, los valores de ruta **se han reducido** ambos al mismo valor normalizado, `/weather.txt`. Esta **es** la función principal del método `normalize()`: **permitirnos** comparar mejor diferentes rutas.

#### Recuperando la ruta real del sistema de archivos

Si bien **trabajar** con rutas teóricas **es** útil, a veces **quieres** verificar que la ruta exista dentro del sistema de archivos usando `toRealPath()`. Este método **es** similar a `normalize()` en que **elimina** cualquier símbolo de ruta redundante. También **es** similar a `toAbsolutePath()` en que **unirá** la ruta con el directorio de trabajo actual si la ruta **es** relativa.

A diferencia de esos dos métodos, sin embargo, `toRealPath()` **lanzará** una excepción si la ruta no existe. Además, **seguirá** los enlaces simbólicos, con un parámetro vararg opcional `LinkOption` para **ignorarlos**.

**Digamos** que **tenemos** un sistema de archivos en el que **hay** un enlace simbólico de `/zebra` a `/horse`. ¿**Qué crees** que **imprimirá** lo siguiente, dado un directorio de trabajo actual de `/horse/schedule`?

```Java
System.out.println(Path.of("/zebra/food.txt").toRealPath());
System.out.println(Path.of(".././food.txt").toRealPath());
```

La salida de ambas líneas **es** la siguiente:

```
/horse/food.txt
```

En este ejemplo, las rutas absoluta y relativa **se resuelven** ambas al mismo archivo absoluto, ya que el enlace simbólico **apunta** a un archivo real dentro del sistema de archivos. También **podemos usar** el método `toRealPath()` para **obtener** acceso al directorio de trabajo actual como un objeto `Path`.

```Java
System.out.println(Path.of(".").toRealPath());
```

#### Revisando las API de rutas NIO.2

**Hemos cubierto** muchos métodos de instancia de `Path` en esta sección. La Tabla 14.5 **los** enumera para su revisión.

**TABLA 14.5** API de `Path`

| **Descripción** | **Método de instancia `Path`** |
|---|---|
| Ruta del archivo como cadena | `String toString()` |
| Segmento único | `Path getName(int index)` |
| Número de segmentos | `int getNameCount()` |
| Segmentos en un rango | `Path subpath(int beginIndex, int endIndex)` |
| Segmento final | `Path getFileName()` |
| Padre inmediato | `Path getParent()` |
| Segmento de nivel superior | `Path getRoot()` |
| Concatenar rutas | `Path resolve(String p)`<br>`Path resolve(Path p)` |
| Construir la ruta a una proporcionada | `Path relativize(Path p)` |
| Eliminar partes redundantes de la ruta | `Path normalize()` |
| Seguir enlaces simbólicos para encontrar la ruta en el sistema de archivos | `Path toRealPath()` |

### Creando, moviendo y eliminando archivos y directorios

Dado que crear, mover y eliminar presentan ciertos matices, los detallamos en esta sección.

#### Creando directorios

Para crear un directorio, usamos estos métodos de `Files`:

```Java
public static Path createDirectory(Path dir, FileAttribute<?>… attrs) throws IOException

public static Path createDirectories(Path dir, FileAttribute<?>… attrs) throws IOException
```

El método `createDirectory()` **creará** un directorio y **lanzará** una excepción si ya existe o si las rutas (_path_) que conducen al directorio no existen. El método `createDirectories()` **crea** el directorio de destino junto con todos los directorios padre que no existan y que conduzcan a la ruta. Si todos los directorios ya existen, `createDirectories()` simplemente **completará** su ejecución sin hacer nada. Esto es útil en situaciones en las que quieres **asegurarte** de que un directorio exista y crearlo si no existe.

Ambos métodos también **aceptan** una lista opcional de valores `FileAttribute<?>` que se aplicarán al directorio o directorios recién creados. **Hablamos** de los atributos de archivo hacia el final del capítulo.

El siguiente ejemplo **muestra** cómo crear directorios:

```Java
Files.createDirectory(Path.of("/bison/field"));
Files.createDirectories(Path.of("/bison/field/pasture/green"));
```

El primer ejemplo **crea** un directorio nuevo, `field`, en el directorio `/bison`, suponiendo que `/bison` existe; de lo contrario, se lanza una excepción. Contrasta esto con el segundo ejemplo, que **crea** el directorio `green` junto con cualquiera de los siguientes directorios padre si aún no existen, incluidos `bison`, `field` y `pasture`.

#### Copiando archivos

La clase `Files` **proporciona** un método para copiar archivos y directorios dentro del sistema de archivos.

```Java
public static Path copy(Path source, Path target, CopyOption… options) throws IOException
```

El método **copia** un archivo o directorio de una ubicación a otra usando objetos `Path`. El siguiente ejemplo **muestra** cómo copiar un archivo y un directorio:

```Java
Files.copy(Path.of("/panda/bamboo.txt"), Path.of("/panda-save/bamboo.txt"));

Files.copy(Path.of("/turtle"), Path.of("/turtleCopy"));
```

Cuando se copian directorios, la copia **es** superficial. Una copia superficial **significa** que los archivos y subdirectorios dentro del directorio no se copian. Una copia profunda **significa** que se copia el árbol completo, incluido todo su contenido y subdirectorios. Una copia profunda normalmente **requiere** recursión, en la que un método se llama a sí mismo.

```Java
public void copyPath(Path source, Path target) {
   try {
      Files.copy(source, target);
      if(Files.isDirectory(source))
         try (Stream<Path> s = Files.list(source)) {
            s.forEach(p -> copyPath(p, target.resolve(p.getFileName())));
         }
   } catch(IOException e) {
      // Handle exception
   }
}
```

El método primero **copia** la ruta, ya sea un archivo o un directorio. Si es un directorio, solo **se realiza** una copia superficial. A continuación, **comprueba** si la ruta es un directorio y, si lo es, **realiza** una copia recursiva de cada uno de sus elementos.

#### Copiando y reemplazando archivos

De manera predeterminada, si el destino ya existe, el método `copy()` **lanzará** una excepción. Puedes **cambiar** este comportamiento proporcionando al método el valor de enumeración `StandardCopyOption.REPLACE_EXISTING`. La siguiente llamada al método **sobrescribirá** el archivo `movie.txt` si ya existe:

```Java
Files.copy(Path.of("book.txt"), Path.of("movie.txt"), StandardCopyOption.REPLACE_EXISTING);
```

Para el examen, **necesitas saber** que sin la opción `REPLACE_EXISTING`, este método **lanzará** una excepción si el archivo ya existe.

#### Copiando archivos con flujos de E/S

La clase `Files` **incluye** dos métodos `copy()` que operan con flujos de E/S (_I/O_).

```Java
public static long copy(InputStream in, Path target, CopyOption… options) throws IOException

public static long copy(Path source, OutputStream out) throws IOException
```

El primer método **lee** el contenido de un flujo (_stream_) de E/S y **escribe** la salida en un archivo. El segundo método **lee** el contenido de un archivo y **escribe** la salida en un flujo de E/S. Estos métodos **son** bastante convenientes si necesitas leer o escribir datos desde o hacia el disco rápidamente.

A continuación **se muestran** ejemplos de cada método `copy()`:

```Java
try (var is = new FileInputStream("source-data.txt")) {
   // Write I/O stream data to a file
   Files.copy(is, Path.of("/mammals/wolf.txt"));
}

Files.copy(Path.of("/fish/clown.xsl"), System.out);
```

Aunque usamos `FileInputStream` en el primer ejemplo, el flujo de E/S podría **haber sido** cualquier flujo válido, incluidas conexiones a sitios web, recursos de flujo en memoria, etc. El segundo ejemplo **imprime** el contenido de un archivo directamente en el flujo `System.out`.

#### Copiando archivos en un directorio

Para el examen, es importante que **entiendas** cómo opera el método `copy()` tanto en archivos como en directorios. Por ejemplo, digamos que tenemos un archivo, `food.txt`, y un directorio, `/enclosure`. Tanto el archivo como el directorio existen. ¿Qué crees que **es** el resultado de ejecutar el siguiente proceso?

```Java
var file = Path.of("food.txt");
var directory = Path.of("/enclosure");
Files.copy(file, directory);
```

Si **dijiste** que crearía un archivo nuevo en `/enclosure/food.txt`, estás muy lejos de la respuesta. Lanza una excepción. El comando **intenta** crear un archivo nuevo llamado `/enclosure`. Dado que la ruta `/enclosure` ya existe, se lanza una excepción en tiempo de ejecución.

Por otro lado, si el directorio no existiera, el proceso **crearía** un archivo nuevo con el contenido de `food.txt`, pero el archivo se llamaría `/enclosure`. Recuerda que **dijimos** que los archivos pueden no necesitar tener extensiones, y en este ejemplo eso importa.

Este comportamiento **se aplica** tanto al método `copy()` como al método `move()`, el cual **cubrimos** a continuación. Por si te **interesa**, la forma correcta de copiar el archivo en el directorio es hacer lo siguiente:

```Java
var file = Path.of("food.txt");
var directory = Path.of("/enclosure/food.txt");
Files.copy(file, directory);
```

#### Moviendo o renombrando rutas con `move()`

La clase `Files` **proporciona** un método útil para mover o renombrar archivos y directorios.

```Java
public static Path move(Path source, Path target, CopyOption… options) throws IOException
```

El siguiente código de ejemplo **usa** el método `move()`:

```Java
Files.move(Path.of("C:\\zoo"), Path.of("C:\\zoo-new"));

Files.move(Path.of("C:\\user\\addresses.txt"), Path.of("C:\\zoo-new\\addresses2.txt"));
```

El primer ejemplo **renombra** el directorio `zoo` en un directorio `zoo-new`, manteniendo todo el contenido original del directorio de origen. El segundo ejemplo **mueve** el archivo `addresses.txt` del directorio `user` al directorio `zoo-new` y lo **renombra** `addresses2.txt`.

#### Similitudes entre `move()` y `copy()`

Al igual que `copy()`, `move()` **requiere** `REPLACE_EXISTING` para sobrescribir el destino si existe; de lo contrario, **lanzará** una excepción. También al igual que `copy()`, `move()` **no pondrá** un archivo dentro de un directorio si el origen es un archivo y el destino es un directorio. En su lugar, **creará** un archivo nuevo con el nombre del directorio.

#### Realizando una operación atómica

Otro valor de enumeración que **necesitas conocer** para el examen al trabajar con el método `move()` es el valor `StandardCopyOption.ATOMIC_MOVE`.

```Java
Files.move(Path.of("mouse.txt"), Path.of("gerbil.txt"), StandardCopyOption.ATOMIC_MOVE);
```

Quizá **recuerdes** la propiedad atómica del Capítulo 13, «Concurrencia», y el principio de una operación atómica es similar. Una operación atómica **es** aquella en la que un archivo **se mueve** dentro del sistema de archivos como una única operación indivisible. Dicho de otra manera, cualquier proceso que **monitorea** el sistema de archivos nunca **ve** un archivo incompleto o parcialmente escrito. Si el sistema de archivos no **admite** esta característica, se lanzará un `AtomicMoveNotSupportedException`.

**Ten en cuenta** que, aunque `ATOMIC_MOVE` **está** disponible como miembro del tipo `StandardCopyOption`, probablemente **lanzará** una excepción si se pasa a un método `copy()`.

#### Eliminando un archivo con `delete()` y `deleteIfExists()`

La clase `Files` **incluye** dos métodos que eliminan un archivo o directorio vacío dentro del sistema de archivos.

```Java
public static void delete(Path path) throws IOException

public static boolean deleteIfExists(Path path) throws IOException
```

Para eliminar un directorio, este **debe** estar vacío. Ambos métodos **lanzan** una excepción si se operan sobre un directorio no vacío. Además, si la ruta es un enlace simbólico, el enlace simbólico **se eliminará**, no la ruta a la que el enlace simbólico apunta.

Los métodos **difieren** en cómo manejan una ruta que no existe. El método `delete()` **lanza** una excepción si la ruta no existe, mientras que el método `deleteIfExists()` **devuelve** `true` si la eliminación fue exitosa o `false` en caso contrario. De manera similar a `createDirectories()`, `deleteIfExists()` **es** útil en situaciones en las que quieres **asegurarte** de que una ruta no exista y eliminarla si existe.

Aquí **proporcionamos** código de ejemplo que realiza operaciones `delete()`:

```Java
Files.delete(Path.of("/vulture/feathers.txt"));
Files.deleteIfExists(Path.of("/pigeon"));
```

El primer ejemplo **elimina** el archivo `feathers.txt` del directorio `vulture`, y **lanza** un `NoSuchFileException` si el archivo o el directorio no existen. El segundo ejemplo **elimina** el directorio `pigeon`, suponiendo que está vacío. Si el directorio `pigeon` no existe, la segunda línea **no lanzará** una excepción.

#### Comparando archivos con `isSameFile()` y `mismatch()`

Dado que una ruta puede incluir símbolos de ruta y enlaces simbólicos dentro de un sistema de archivos, no se puede **confiar** en el método `equals()` para saber si dos instancias de `Path` **se refieren** al mismo archivo. Afortunadamente, existe el método `isSameFile()`. Este método **recibe** dos objetos `Path` como entrada, **resuelve** todos los símbolos de ruta y **sigue** los enlaces simbólicos. A pesar del nombre, el método también **puede usarse** para determinar si dos objetos `Path` **se refieren** al mismo directorio.

Aunque la mayoría de los usos de `isSameFile()` **lanzará** una excepción si las rutas no existen, hay un caso especial en el que no lo hace. Si los dos objetos de ruta **son** iguales en términos de `equals()`, el método simplemente **devolverá** `true` sin comprobar si el archivo existe.

Supón que el sistema de archivos existe, tal como se muestra en la siguiente imagen, con un enlace simbólico desde `/animals/snake` hasta `/animals/cobra`.

![[Comparación de unicidad de archivos.svg]]

Dada la estructura definida en la siguiente imagen, ¿qué **produce** el siguiente código?

```Java
System.out.println(Files.isSameFile(Path.of("/animals/cobra"), Path.of("/animals/snake")));

System.out.println(Files.isSameFile(Path.of("/animals/monkey/ears.png"), Path.of("/animals/wolf/ears.png")));
```

Como `snake` es un enlace simbólico hacia `cobra`, el primer ejemplo **produce** `true`. En el segundo ejemplo, las rutas **se refieren** a archivos diferentes, así que se **imprime** `false`.

A veces quieres **comparar** el contenido del archivo en lugar de si es físicamente el mismo archivo. Por ejemplo, podríamos tener dos archivos con el texto `hello`. El método `mismatch()` se **introdujo** en Java 12 para ayudarnos aquí. **Recibe** dos objetos `Path` como entrada. El método **devuelve** `-1` si los archivos **son** iguales; de lo contrario, **devuelve** el índice de la primera posición del archivo que difiere.

```Java
System.out.println(Files.mismatch(Path.of("/animals/monkey.txt"), Path.of("/animals/wolf.txt")));
```

Supón que `monkey.txt` contiene el nombre Harold y `wolf.txt` contiene el nombre Howler. El código anterior **imprime** `1` en ese caso porque la segunda posición **difiere**, y en Java **usamos** indexación basada en cero. Dados esos valores, ¿qué crees que **imprime** este código?

```Java
System.out.println(Files.mismatch(Path.of("/animals/wolf.txt"), Path.of("/animals/monkey.txt")));
```

La respuesta **es** la misma que en el ejemplo anterior. El código **imprime** `1` de nuevo. El método `mismatch()` **es** simétrico y **devuelve** el mismo resultado sin importar el orden de los parámetros.
