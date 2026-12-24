Java **incluye** numerosas clases para interactuar con el usuario. Por ejemplo, podrías querer escribir una aplicación que pida al usuario iniciar sesión y luego imprima un mensaje de éxito. Esta sección **recoge** numerosas técnicas para manejar y responder a la entrada del usuario.

### Imprimiendo datos al usuario

Java **incluye** dos instancias de `PrintStream` para proporcionar información al usuario: `System.out` y `System.err`. Si bien `System.out` te **resultará** de sobra conocido, `System.err` podría ser nuevo para ti. La sintaxis para invocar y usar `System.err` es la misma que para `System.out`, pero **se usa** para reportar errores al usuario en un flujo (_stream_) de E/S (_I/O_) separado de la información de salida regular.

```Java
try (var in = new FileInputStream("zoo.txt")) {
   System.out.println("Found file!");
} catch (FileNotFoundException e) {
   System.err.println("File not found!");
}
```

¿Cómo **difieren** en la práctica? En parte, **depende** de qué esté ejecutando el programa. Por ejemplo, si **estás** ejecutando desde una línea de comandos, es probable que **impriman** el texto en el mismo formato. Por otro lado, si **estás** trabajando en un entorno de desarrollo integrado (IDE), podrían imprimir el texto de `System.err` en un color diferente. Finalmente, si el código **se ejecuta** en un servidor, el flujo `System.err` podría escribir en un archivo de registro (_log_) diferente.

> **Escenario del mundo real: Uso de APIs de registro**
>
> Si bien `System.out` y `System.err` **son** increíblemente útiles para depurar aplicaciones independientes o sencillas, **rara vez se utilizan** en el desarrollo profesional de software. La mayoría de las aplicaciones **depende** de un servicio o API de registro (_logging_).
>
> Aunque existen muchas APIs de registro disponibles, **tienden a compartir** una serie de atributos similares. Primero **creas** un objeto de registro estático en cada clase. Luego **registras** un mensaje con un nivel de registro apropiado: `debug()`, `info()`, `warn()` o `error()`. Los métodos `debug()` e `info()` **son** útiles porque permiten registrar cosas que no son errores pero que **pueden resultar** útiles. Por ejemplo:
>
> ```Java
> var logger = Logger.getLogger("errors");
> logger.info("Code is running");
> logger.warning("Code shouldn't have done that");
> ```
>
> También puedes usar el método `log()` y proporcionar el nivel programáticamente:
>
> ```Java
> logger.log(Level.SEVERE, "You should worry");
> ```

### Leyendo la entrada como un flujo de E/S

`System.in` **retorna** un `InputStream` y **se usa** para obtener la entrada de texto del usuario. Comúnmente **se envuelve** con un `BufferedReader` mediante un `InputStreamReader` para utilizar el método `readLine()`.

```Java
var reader = new BufferedReader(new InputStreamReader(System.in));
String userInput = reader.readLine();
System.out.println("You entered: " + userInput);
```

Al ejecutarse, esta aplicación **toma** primero el texto del usuario hasta que este **pulsa** la tecla Intro. Luego **imprime** en pantalla el texto que el usuario introdujo.

### Cerrando los flujos del sistema

Quizás hayas notado que nunca **creamos** ni **cerramos** `System.out`, `System.err` e `System.in` cuando los utilizamos. De hecho, ¡**son** los únicos flujos de E/S de todo el capítulo sobre los que no **usamos** un bloque try-with-resources!

Como **son** objetos estáticos, los flujos del `System` **se comparten** en toda la aplicación. La JVM los crea y los abre por nosotros. **Pueden** usarse en una sentencia try-with-resources o llamando a `close()`, aunque **no se recomienda** cerrarlos. Cerrar los flujos del `System` **los deja** permanentemente indisponibles para todos los hilos del resto del programa.

¿Qué **crees** que imprime el siguiente fragmento de código?

```Java
try (var out = System.out) {}
System.out.println("Hello");
```

**Nada.** No imprime nada. Los métodos de `PrintStream` no **lanzan** ninguna excepción comprobable (_checked exception_) y **confían** en `checkError()` para reportar errores, por lo que **fallan** en silencio.

¿Y este ejemplo?

```Java
try (var err = System.err) {}
System.err.println("Hello");
```

Este también no imprime nada. Al igual que `System.out`, `System.err` **es** un `PrintStream`. Incluso si **lanzara** una excepción, nos **costaría** verla, ya que nuestro flujo de E/S para reportar errores **está cerrado**. Cerrar `System.err` es una idea particularmente mala, ya que las trazas de pila (_stack traces_) de todas las excepciones quedarían ocultas.

Finalmente, ¿qué **crees** que hace este fragmento de código?

```Java
var reader = new BufferedReader(new InputStreamReader(System.in));
try (reader) {}
String data = reader.readLine(); // IOException
```

Imprime una excepción en tiempo de ejecución. A diferencia de la clase `PrintStream`, la mayoría de las implementaciones de `InputStream` **lanzarán** una excepción si **intentas** operar sobre un flujo de E/S cerrado.

### Obteniendo entrada con `Console`

La clase `java.io.Console` **está** diseñada específicamente para manejar interacciones con el usuario. A fin de cuentas, `System.in` y `System.out` **son** solo flujos crudos, mientras que `Console` **es** una clase con numerosos métodos centrados en la entrada del usuario.

La clase `Console` **es** un singleton porque solo **es accesible** desde un método fábrica y la JVM **crea** una sola instancia de ella. Por ejemplo, si te encuentras con código en el examen como el siguiente, este no compila, ya que los constructores son todos privados:

```Java
Console c = new Console();        // NO COMPILA
```

El siguiente fragmento **muestra** cómo obtener un `Console` y usarlo para recuperar la entrada del usuario:

```Java
Console console = System.console();
if (console != null) {
   String userInput = console.readLine();
   console.writer().println("You entered: " + userInput);
   console.flush();
} else {
   System.err.println("Console not available");
}
```

> **Nota:** El objeto `Console` puede no estar disponible, dependiendo de dónde **se llame** al código. Si no **está** disponible, `System.console()` retorna `null`. ¡**Es imperativo** comprobar que el valor no sea nulo antes de intentar usar un objeto `Console`!

Este programa **recupera** primero una instancia de `Console` y **verifica** que esté disponible, imprimiendo un mensaje a `System.err` si no lo está. Si **está** disponible, el programa **recupera** una línea de entrada del usuario e **imprime** el resultado. `flush()` **sirve** para asegurar que la salida se escriba. Como **habrás notado**, este ejemplo **es** similar al ejemplo anterior de lectura de la entrada del usuario con `System.in` y `System.out`.

### Obteniendo los flujos de E/S subyacentes

La clase `Console` **incluye** el acceso a dos flujos para leer y escribir datos.

```Java
public Reader reader()
public PrintWriter writer()
```

Acceder a estas clases **es** análogo a llamar directamente a `System.in` y `System.out`, aunque **usan** flujos de caracteres en lugar de flujos de bytes. De este modo, **son** más apropiados para manejar datos de texto.

### Formateando datos de la consola

En el Capítulo 4, **aprendiste** sobre el método `format()` de `String`; y en el Capítulo 11, "Excepciones y localización", **trabajaste** con formateo mediante locales. Convenientemente, cada clase de flujo de impresión **incluye** un método `format()`, que **incluye** una versión sobrecargada que recibe un `Locale` para combinar ambas cosas:

```Java
// PrintStream
public PrintStream format(String format, Object… args)
public PrintStream format(Locale loc, String format, Object… args)

// PrintWriter
public PrintWriter format(String format, Object… args)
public PrintWriter format(Locale loc, String format, Object… args)
```

> **Nota:** Por conveniencia (así como para hacer que los desarrolladores de C se sientan más cómodos), Java **incluye** métodos `printf()`, que **funcionan** de forma idéntica a los métodos `format()`. Lo único que **necesitas saber** sobre estos métodos es que **son** intercambiables con `format()`.

**Veamos** cómo usar varios métodos para imprimir información al usuario:

```Java
Console console = System.console();
if (console == null) {
   throw new RuntimeException("Console not available");
} else {
   console.writer().println("Welcome to Our Zoo!");
   console.format("It has %d animals and employs %d people", 391, 25);
   console.writer().println();
   console.printf("The zoo spans %5.1f acres", 128.91);
   console.flush();
}
```

Suponiendo que `Console` esté disponible en tiempo de ejecución, imprime lo siguiente:

```
Welcome to Our Zoo!
It has 391 animals and employs 25 people
The zoo spans 128.9 acres
```

> **Nota:** `PrintStream` y `PrintWriter` **son** similares, ya que ambos **admiten** muchos de los mismos métodos sobrecargados. Una diferencia **es** que `PrintStream` **convertirá** caracteres en bytes usando la codificación proporcionada (o la codificación de caracteres predeterminada). Además, solo `PrintStream` **permite** trabajar directamente con los bytes crudos.

### Leyendo datos de la consola

La clase `Console` **incluye** cuatro métodos para obtener datos de texto regular del usuario.

```Java
public String readLine()
public String readLine(String fmt, Object… args)

public char[] readPassword()
public char[] readPassword(String fmt, Object… args)
```

Al igual que usar `System.in` con un `BufferedReader`, el método `readLine()` de `Console` **lee** la entrada hasta que el usuario **pulsa** la tecla Intro. La versión sobrecargada de `readLine()` **muestra** un mensaje con formato antes de solicitar la entrada.

Los métodos `readPassword()` **son** similares al método `readLine()`, con dos diferencias importantes:

- El texto que el usuario escribe **no se refleja** ni se muestra en pantalla mientras lo teclea. Ten en cuenta que la contraseña **no se cifra**.
- Los datos **se retornan** como `char[]` en lugar de `String`.

La primera característica **mejora** la seguridad al no mostrar la contraseña en pantalla si alguien **resulta** estar sentado a tu lado. La segunda **impide** que las contraseñas entren en el pool de cadenas (_String pool_).

### Revisando los métodos de `Console`

El último ejemplo de código que presentamos **hace** una serie de preguntas al usuario e **imprime** resultados basados en esta información utilizando muchos de los diversos métodos que aprendimos en esta sección:

```Java
Console console = System.console();
if (console == null) {
   throw new RuntimeException("Console not available");
} else {
   String name = console.readLine("Please enter your name: ");
   console.writer().format("Hi %s", name);
   console.writer().println();

   console.format("What is your address? ");
   String address = console.readLine();

   char[] password = console.readPassword("Enter a password " + "between %d and %d characters: ", 5, 10);
   char[] verify = console.readPassword("Enter the password again: ");
   console.printf("Passwords " + (Arrays.equals(password, verify) ? "match" : "do not match"));
   console.flush();
}
```

Suponiendo que `Console` esté disponible, la salida debería parecerse a la siguiente:

```
Please enter your name: Max
Hi Max
What is your address? Spoonerville
Enter a password between 5 and 10 characters:
Enter the password again:
Passwords match
```
