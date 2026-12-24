¿Qué pueden hacer las aplicaciones de Java fuera del ámbito de administrar objetos y atributos en memoria? ¿Cómo pueden guardar los datos para que la información no se pierda cada vez que se termina el programa? ¡**Usan** archivos, por supuesto! Puedes **diseñar** código que escriba el estado actual de una aplicación en un archivo cada vez que la aplicación se cierra y luego recargue los datos cuando la aplicación se ejecute la siguiente vez. De esta manera, la información se **conserva** entre ejecuciones del programa.

Este capítulo se **centra** en usar las APIs de E/S (_input/output_) y NIO.2 (_non-blocking I/O_) para interactuar con archivos y flujos de E/S (_streams_). El enfoque preferido para trabajar con archivos y directorios en las aplicaciones de software más recientes es usar NIO.2 en lugar de E/S siempre que sea posible. Sin embargo, **verás** que las dos están relacionadas y ambas se **usan** ampliamente.

**Comenzamos** describiendo cómo se organizan los archivos y directorios dentro de un sistema de archivos y **mostramos** cómo acceder a ellos con la clase `File` y la interfaz `Path`. Luego **mostramos** cómo trabajar con archivos y directorios. **Terminamos** este capítulo con temas avanzados como serializar datos, leer la entrada del usuario en tiempo de ejecución usando la clase `Console` e interactuar con los atributos de los archivos.

> **Nota:** NIO es la sigla de API de entrada/salida no bloqueante (_non-blocking input/output_) y a veces se la conoce como nuevo I/O. El examen cubre la versión 2 de NIO. Existió una versión 1 que cubría canales, pero no está en el examen.

**Comenzamos** este capítulo repasando qué son los archivos y directorios dentro de un sistema de archivos. También **presentamos** la clase `File` y la interfaz `Path`, junto con cómo **crearlas**.

### Conceptualizando el sistema de archivos

**Empecemos** por lo básico. Los datos se **almacenan** en dispositivos de almacenamiento permanente, como discos duros y tarjetas de memoria. Un archivo dentro del dispositivo de almacenamiento **contiene** datos. Los archivos se **organizan** en jerarquías usando directorios. Un directorio **es** una ubicación que puede contener archivos así como otros directorios.

Al **trabajar** con directorios en Java, a menudo los **tratamos** como archivos. De hecho, **usamos** muchas de las mismas clases e interfaces para operar con archivos y directorios. Por ejemplo, un archivo y un directorio pueden **renombrarse** con el mismo método de Java. En este capítulo, a menudo **decimos** archivo para referirnos a un archivo o a un directorio.

Para **interactuar** con archivos, necesitamos **conectarnos** al sistema de archivos. El sistema de archivos **es** el encargado de leer y escribir datos dentro de una computadora. Diferentes sistemas operativos **usan** diferentes sistemas de archivos para administrar sus datos. Por ejemplo, los sistemas basados en Windows **usan** un sistema de archivos distinto de los basados en Unix. Para el examen, solo necesitas saber cómo **emitir** comandos usando las APIs de Java. La JVM se **conectará** automáticamente al sistema de archivos local, lo que te permite realizar las mismas operaciones en múltiples plataformas.

A continuación, el directorio raíz **es** el directorio más alto del sistema del que **heredan** todos los archivos y directorios. En Windows, se **denota** con una letra de unidad como `C:\`, mientras que en Linux se **denota** con una sola barra inclinada hacia adelante, `/`.

Una ruta (_path_) **es** una representación de un archivo o directorio dentro de un sistema de archivos. Cada sistema de archivos **define** su propio carácter separador de rutas que se usa entre las entradas de directorio. El valor a la izquierda de un separador **es** el padre del valor a la derecha del separador. Por ejemplo, el valor de ruta `/user/home/zoo.txt` **significa** que el archivo `zoo.txt` está dentro del directorio `home`, y que el directorio `home` está dentro del directorio `user`.

> **Separadores de archivos del sistema operativo**
>
> Diferentes sistemas operativos **varían** en el formato de los nombres de ruta. Por ejemplo, los sistemas basados en Unix **usan** la barra inclinada hacia adelante, `/`, para las rutas, mientras que los sistemas basados en Windows **usan** el carácter de barra invertida, `\`. Dicho esto, muchos lenguajes de programación y sistemas de archivos **admiten** ambos tipos de barras al escribir instrucciones de ruta. Java **ofrece** una propiedad del sistema para recuperar el carácter separador local del entorno actual:
>
> ```Java
> System.out.print(System.getProperty("file.separator"));
> ```

La siguiente imagen **muestra** cómo se **organizan** de forma jerárquica un directorio y un sistema de archivos.

![[Jerarquía de archivos y directorios.svg]]

Este diagrama **muestra** el directorio raíz, `C:`, que **contiene** dos directorios, `app` y `zoo`, junto con el archivo `info.txt`. Dentro del directorio `app` **hay** dos carpetas más, `animals` y `employees`, junto con el archivo `java.exe`. Finalmente, el directorio `animals` **contiene** dos archivos, `Bear.java` y `Bear.class`.

**Usamos** rutas absolutas y relativas para el archivo o directorio dentro del sistema de archivos. La ruta absoluta de un archivo o directorio **es** la ruta completa desde el directorio raíz hasta el archivo o directorio, **incluyendo** todos los subdirectorios que **contienen** al archivo o directorio. Alternativamente, la ruta relativa de un archivo o directorio **es** la ruta desde el directorio de trabajo actual hasta el archivo o directorio. Por ejemplo, la siguiente **es** una ruta absoluta al archivo `Bear.java`:

```
C:\app\animals\Bear.java
```

La siguiente **es** una ruta relativa al mismo archivo, suponiendo que el directorio actual del usuario esté **establecido** en `C:\app`:

```
animals\Bear.java
```

**Determinar** si una ruta es relativa o absoluta **depende** del sistema de archivos. Para **ajustarnos** al examen, **adoptamos** las siguientes convenciones:

- Si una ruta **comienza** con una barra inclinada (`/`), es absoluta, con `/` como directorio raíz, como `/bird/parrot.png`.
- Si una ruta **comienza** con una letra de unidad (`C:`), es absoluta, con la letra de unidad como directorio raíz, como `C:/bird/info`.
- De lo contrario, es una ruta relativa, como `bird/parrot.png`.

Las rutas absolutas y relativas **pueden contener** símbolos de ruta. Un símbolo de ruta **es** uno de una serie reservada de caracteres con significado especial en algunos sistemas de archivos. Para el examen, hay dos símbolos de ruta que **necesitas** conocer, listados en la Tabla 14.1.

**TABLA 14.1** Símbolos del sistema de archivos

| **Símbolo** | **Descripción** |
|---|---|
| `.` | Una referencia al directorio actual |
| `..` | Una referencia al padre del directorio actual |

**Mira** la siguiente imagen; **supón** que el directorio actual es `/fish/shark/hammerhead`. En este caso, `../swim.txt` **es** una ruta relativa válida equivalente a `/fish/shark/swim.txt`. Del mismo modo, `./play.png` **hace referencia** a `play.png` en el directorio actual. Estos símbolos también **pueden combinarse** para lograr un efecto mayor. Por ejemplo, `../../clownfish` **es** una ruta relativa equivalente a `/fish/clownfish` dentro del sistema de archivos.

![[Rutas relativas usando símbolos de ruta.svg]]

A veces **verás** símbolos de ruta que son redundantes o innecesarios. Por ejemplo, la ruta absoluta `/fish/clownfish/../shark/./swim.txt` **puede simplificarse** a `/fish/shark/swim.txt`. **Veremos** cómo manejar estas redundancias más adelante en el capítulo cuando **cubramos** `normalize()`.

Un enlace simbólico (_symbolic link_) **es** un archivo especial dentro de un sistema de archivos que **sirve** como referencia o puntero a otro archivo o directorio. **Supongamos** que tenemos un enlace simbólico desde `/zoo/user/favorite` hasta `/fish/shark`. La carpeta `shark` y sus elementos **pueden accederse** directamente o a través del enlace simbólico. Por ejemplo, las dos siguientes rutas **hacen referencia** al mismo archivo:

```
/fish/shark/swim.txt
/zoo/user/favorite/swim.txt
```

En general, los enlaces simbólicos **son transparentes** para el usuario, ya que el sistema operativo **se encarga** de resolver la referencia al archivo real. Si bien las APIs de E/S no admiten enlaces simbólicos, NIO.2 **incluye** soporte completo para crear, detectar y navegar enlaces simbólicos dentro del sistema de archivos.

### Creando un archivo o una ruta

Para **hacer** algo útil, primero **necesitas** un objeto que **represente** la ruta hacia un archivo o directorio particular en el sistema de archivos. Usando la E/S heredada (_legacy I/O_), esta **es** la clase `java.io.File`, mientras que con NIO.2 **es** la interfaz `java.nio.file.Path`. La clase `File` y la interfaz `Path` no **pueden** leer ni escribir datos dentro de un archivo, aunque se **pasan** como referencia a otras clases, como **verás** en este capítulo.

> **Nota:** Recuerda que una `File` o una `Path` puede representar un archivo o un directorio.

#### Creando un archivo

La clase `File` se **crea** llamando a su constructor. Este código **muestra** tres constructores diferentes:

```Java
File zooFile1 = new File("/home/tiger/data/stripes.txt");
File zooFile2 = new File("/home/tiger", "data/stripes.txt");

File parent = new File("/home/tiger");
File zooFile3 = new File(parent, "data/stripes.txt");

System.out.println(zooFile1.exists());
```

Los tres **crean** un objeto `File` que **apunta** a la misma ubicación en disco. Si pasáramos `null` como padre en el último constructor, este se **ignoraría** y el método se **comportaría** de la misma manera que el constructor de un solo `String`. Para variar, también **mostramos** cómo saber si el archivo existe en el sistema de archivos.

#### Creando una ruta

Dado que `Path` **es** una interfaz, no **podemos** crear una instancia directamente. ¡Al fin y al cabo, las interfaces no **tienen** constructores! La forma más común de **crear** una `Path` es la siguiente:

```Java
public static Path of(String first, String… more)
```

Los dos siguientes ejemplos **hacen referencia** al mismo archivo en disco:

```Java
Path zooPath1 = Path.of("/home/tiger/data/stripes.txt");
Path zooPath2 = Path.of("/home", "tiger", "data", "stripes.txt");

System.out.println(Files.exists(zooPath1));
```

El método **permite** pasar un parámetro varargs para añadir elementos adicionales de la ruta. Los valores se **combinan** y se **separan** automáticamente mediante el separador de archivos dependiente del sistema operativo. También **mostramos** la clase auxiliar `Files`, que puede **comprobar** si el archivo existe en el sistema de archivos. ¡Más sobre la clase `Files` en un momento!

> **Otras formas de crear una ruta**
>
> **Existen** otras tres formas de crear una `Path` que podrían aparecer en el examen. Una forma más antigua de **crear** una `Path` es usar la clase auxiliar `Paths`.
>
> ```Java
> Path zooPath1 = Paths.get("/home", "tiger", "data", "stripes.txt");
> ```
>
> Este método **tiene** exactamente la misma firma que el método `Path.of()`, lo que **significa** que acepta un parámetro varargs. Según el Javadoc, la clase `Paths` **puede** quedar obsoleta en el futuro, así que deberías usar `Path.of()` en su lugar.
>
> Internamente, `Path.of()` en realidad **usa** la clase auxiliar `FileSystems` para crear una `Path`, lo que **significa** que puedes llamarla directamente:
>
> ```Java
> Path zooPath2 = FileSystems.getDefault().getPath("/home/tiger/data/stripes.txt");
> ```
>
> Finalmente, una `Path` también **se puede crear** usando un identificador de recurso uniforme (_uniform resource identifier_, URI). **Comienza** con un esquema que indica el tipo de recurso, seguido de un valor de ruta, como `file://` para sistemas de archivos locales y `https://` para sistemas de archivos remotos.
>
> ```Java
> Path zooPath3 = Path.of(URI.create("https://www.selikoff.net"));
> ```

### Cambiando entre `File` y `Path`

Dado que `File` y `Path` **hacen referencia** a ubicaciones en disco, **es útil** poder convertir entre una y otra. Afortunadamente, Java **facilita** esto al proporcionar métodos para hacerlo:

```Java
File file = new File("rabbit");
Path newPath = file.toPath();
File backToFile = newPath.toFile();
```

Muchas bibliotecas antiguas **usan** `File`, lo que **hace conveniente** poder obtener un `File` a partir de una `Path` y viceversa. Al trabajar con aplicaciones más nuevas, deberías **apoyarte** en la interfaz `Path` de NIO.2, ya que **contiene** muchas más características.
