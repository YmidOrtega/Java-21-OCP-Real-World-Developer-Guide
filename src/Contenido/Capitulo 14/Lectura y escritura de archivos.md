**Hay** varias formas de **leer** y **escribir** en un archivo. **Mostramos** cómo hacerlo en esta sección al copiar un archivo en otro.

### Usando flujos de E/S

Los flujos de E/S (_I/O_) **tratan** sobre la lectura y la escritura de datos, así que no **debería** sorprender que los métodos más importantes **sean** `read()` y `write()`. Tanto `InputStream` como `Reader` **declaran** un método `read()` para leer datos de bytes desde un flujo (_stream_) de E/S. Del mismo modo, `OutputStream` y `Writer` **definen** un método `write()` para escribir un byte en el flujo.

Los siguientes métodos `copyStream()` **muestran** un ejemplo de **leer** todos los valores de un `InputStream` y un `Reader` y **escribirlos** en un `OutputStream` y un `Writer`, respectivamente. En ambos ejemplos, -1 **se usa** para **indicar** el final del flujo.

```Java
void copyStream(InputStream in, OutputStream out) throws IOException {
   int b;
   while ((b = in.read()) != -1) {
      out.write(b);
   }
}

void copyStream(Reader in, Writer out) throws IOException {
   int b;
   while ((b = in.read()) != -1) {
      out.write(b);
   }
}
```

**Espera** un momento. **Dijimos** que estamos leyendo y escribiendo bytes, ¿entonces por qué los métodos usan `int` en lugar de `byte`? **Recuerda** que el tipo de datos `byte` **tiene** un rango de 256 caracteres. Necesitaban un valor extra para indicar el final de un flujo de E/S. Los autores de Java **decidieron** usar un tipo de datos más grande, `int`, para que valores especiales como -1 indicaran el final de un flujo de E/S. Las clases de flujo de salida usan `int` también, para ser coherentes con las clases de flujo de entrada.

**Leer** y escribir un byte a la vez no **es** una manera especialmente eficiente de hacerlo. Afortunadamente, **existen** métodos sobrecargados para leer y escribir varios bytes a la vez. Los valores de offset y length **se aplican** al propio arreglo. Por ejemplo, un offset de 3 y una longitud de 5 indican que el flujo debería leer hasta cinco bytes/caracteres de datos y colocarlos en el arreglo a partir de la posición 3. **Veamos** un ejemplo:

```Java
10: void copyStream(InputStream in, OutputStream out) throws IOException {
11:    int batchSize = 1024;
12:    var buffer = new byte[batchSize];
13:    int lengthRead;
14:    while ((lengthRead = in.read(buffer, 0, batchSize))> 0) {
15:         out.write(buffer, 0, lengthRead);
16:         out.flush();
17:     }
```

En lugar de leer los datos un byte a la vez, **leemos** y **escribimos** hasta 1024 bytes a la vez en las líneas 14–15. El valor de retorno `lengthRead` **es** fundamental para determinar si estamos al final del flujo y saber cuántos bytes debemos escribir en nuestro flujo de salida.

A menos que nuestro archivo **sea** un múltiplo de 1024 bytes, la última iteración del bucle `while` **escribirá** algún valor menor a 1024 bytes. Por ejemplo, si el tamaño del búfer (_buffer_) es de 1.024 bytes y el tamaño del archivo es de 1.054 bytes, la última lectura **será** de solo 30 bytes. Si ignoráramos este valor de retorno y en su lugar escribiéramos 1.024 bytes, 994 bytes del bucle anterior **se escribirían** al final del archivo.

También **agregamos** un método `flush()` en la línea 16 para reducir la cantidad de datos que se pierden si la aplicación termina de forma inesperada. Cuando los datos **se escriben** en un flujo de salida, el sistema operativo subyacente no garantiza que los datos lleguen al sistema de archivos de inmediato. El método `flush()` **solicita** que todos los datos acumulados **se escriban** de inmediato en disco. Aun así, no es gratuito. Cada vez que se usa, puede causar una demora notable en la aplicación, especialmente con archivos grandes. A menos que los datos que estés escribiendo sean extremadamente críticos, el método `flush()` **debería** usarse solo de forma intermitente. Por ejemplo, no debería llamarse después de cada escritura, como ocurre en este ejemplo.

Los métodos equivalentes **existen** en `Reader` y `Writer`, pero usan `char` en lugar de `byte`, lo que **hace** que el método `copyStream()` equivalente sea muy similar.

El ejemplo anterior **hace** que leer y escribir un archivo parezca algo mucho más complicado de lo que es. **Se debe** a que usa solo flujos de E/S de bajo nivel. **Intentémoslo** de nuevo usando flujos de alto nivel.

```Java
26: void copyTextFile(File src, File dest) throws IOException {
27:    try (var reader = new BufferedReader(new FileReader(src));
28:       var writer = new BufferedWriter(new FileWriter(dest))) {
29:       String line = null;
30:       while ((line = reader.readLine()) != null) {
31:          writer.write(line);
32:          writer.newLine();
33:          } } }
```

La clave **es** elegir las clases de alto nivel más útiles. En este caso, **tratamos** con un `File`, así que **queremos** usar un `FileReader` y un `FileWriter`. Ambas clases **tienen** constructores que pueden recibir tanto un `String` que representa la ubicación como un `File` directamente.

Si el archivo de origen no **existe**, se **lanzará** una `FileNotFoundException`, que hereda de `IOException`. Si el archivo de destino ya existe, esta implementación lo **sobrescribirá**. **Podemos** pasar un segundo parámetro booleano opcional a `FileWriter` como indicador de anexión si **queremos** cambiar este comportamiento.

También **elegimos** usar un `BufferedReader` y un `BufferedWriter` para poder leer una línea completa a la vez. Esto nos **brinda** los beneficios de leer lotes de caracteres en la línea 30 sin tener que escribir lógica personalizada. La línea 31 **escribe** la línea completa de datos de una sola vez. Dado que leer una línea elimina los saltos de línea, los **agregamos** de nuevo en la línea 32. Las líneas 27 y 28 muestran cómo encadenar constructores. El try-with-resources **se encarga** de cerrar todos los objetos de la cadena.

Ahora **imagina** que queremos datos de bytes en lugar de caracteres. **Necesitaríamos** elegir diferentes clases de alto nivel: `BufferedInputStream`, `BufferedOutputStream`, `FileInputStream` y `FileOutputStream`. **Llamaríamos** a `readAllBytes()` en lugar de `readLine()` y guardaríamos el resultado en un `byte[]` en lugar de un `String`. Finalmente, no **tendríamos** que manejar saltos de línea ya que los datos **son** binarios.

**Podemos** hacerlo un poco mejor que `BufferedOutputStream` y `BufferedWriter` usando un `PrintStream` y un `PrintWriter`. Estas clases **contienen** cuatro métodos clave. Los métodos `print()` y `println()` **imprimen** datos con y sin una línea nueva, respectivamente. También están los métodos `format()` y `printf()`, que **describimos** en la sección sobre interacción con el usuario.

```Java
void copyTextFile(File src, File dest) throws IOException {
    try (var reader = new BufferedReader(new FileReader(src));
    var writer = new PrintWriter(new FileWriter(dest))) {
	   String line = null;
	   while ((line = reader.readLine()) != null)
		   writer.println(line);
	}
}
```

Si bien **usamos** un `String`, **existen** numerosas versiones sobrecargadas de `println()`, que aceptan desde primitivas y valores `String` hasta objetos. Internamente, estos métodos a menudo simplemente **realizan** `String.valueOf()`.

Las clases de flujo de impresión **tienen** la distinción de ser las únicas clases de flujos de E/S que **cubrimos** que no tienen clases de flujo de entrada correspondientes. Y a diferencia de otras clases `OutputStream`, `PrintStream` **tiene** Output en su nombre.

> **Nota:** Puede **sorprenderte** que hayas **estado usando** regularmente un `PrintStream` a lo largo de todo este proyecto. Tanto `System.out` como `System.err` **son** objetos `PrintStream`. Del mismo modo, `System.in`, que es útil para leer la entrada del usuario, **es** un `InputStream`.

A diferencia de la mayoría de los demás flujos de E/S que **hemos cubierto**, los métodos de las clases de flujo de impresión no lanzan ninguna excepción verificada. Si lo **hicieran**, **tendrías** que capturar una excepción verificada cada vez que **llamaras** a `System.out.print()`!

El separador de línea **es** `\n` o `\r\n`, según tu sistema operativo. El método `println()` **se encarga** de esto por ti. Si necesitas obtener el carácter directamente, cualquiera de las siguientes opciones te **lo devolverá** como `String`:

```Java
System.getProperty("line.separator");
System.lineSeparator();
```

### Mejorando con Files

Las API de NIO.2 **proporcionan** formas aún más fáciles de leer y escribir un archivo usando la clase `Files`. **Empecemos** viendo tres formas de copiar un archivo leyendo los datos y escribiéndolos de vuelta:

```Java
private void copyPathAsString(Path input, Path output) throws IOException {
   String string = Files.readString(input);
   Files.writeString(output, string);
}
private void copyPathAsBytes(Path input, Path output) throws IOException {
    byte[] bytes = Files.readAllBytes(input);
    Files.write(output, bytes);
}
private void copyPathAsLines(Path input, Path output) throws IOException {
   List<String> lines = Files.readAllLines(input);
   Files.write(output, lines);
}
```

¡Es bastante conciso! **Puedes** leer un `Path`, es decir, una ruta (_path_), como `String`, como arreglo de bytes o como `List`. **Ten en cuenta** que en los tres casos el archivo completo **se lee** de una sola vez, lo que almacena todo el contenido del archivo en memoria al mismo tiempo. Si el archivo es significativamente grande, puedes provocar un `OutOfMemoryError` al intentar cargarlo todo en memoria. Afortunadamente, **hay** una alternativa. Esta vez, **imprimimos** el archivo a medida que lo leemos.

```Java
private void readLazily(Path path) throws IOException {
   try (Stream<String> s = Files.lines(path)) {
      s.forEach(System.out::println);
   }
}
```

Ahora el contenido del archivo **se lee** y **se procesa** de forma perezosa (_lazy_), lo que significa que solo una pequeña porción del archivo **se almacena** en memoria en cualquier momento. **Llevando** las cosas un paso más allá, podemos aprovechar otros métodos de flujo para un ejemplo más potente.

```Java
try (var s = Files.lines(path)) {
	s
	.filter(f -> f.startsWith("WARN:"))
	.map(f -> f.substring(5))
	.forEach(System.out::println);
}
```

Este código de ejemplo **busca** en un registro (log) las líneas que **empiezan** por WARN:, imprimiendo el texto que les sigue. Suponiendo que el archivo de entrada `sharks.log` **es** el siguiente:

```
INFO:Server starting
DEBUG:Processes available = 10
WARN:No database could be detected
DEBUG:Processes available reset to 0
WARN:Performing manual recovery
INFO:Server successfully started
```

Entonces la salida del ejemplo **sería** la siguiente:

```
No database could be detected
Performing manual recovery
```

Como **puedes** ver, **tenemos** la capacidad de manipular archivos de formas complejas, a menudo con solo unas pocas expresiones cortas.

> **`Files.readAllLines()` frente a `Files.lines()`**
>
> Para el examen, **necesitas saber** la diferencia entre `readAllLines()` y `lines()`. Ambos ejemplos **compilan** y **se ejecutan**.
>
> ```Java
> Files.readAllLines(Path.of("birds.txt")).forEach(System.out::println);
> Files.lines(Path.of("birds.txt")).forEach(System.out::println);
> ```
>
> La primera línea **lee** el archivo completo en memoria y **realiza** una operación de impresión sobre el resultado, mientras que la segunda línea **procesa** cada línea de forma perezosa y la **imprime** a medida que se lee. La ventaja del segundo fragmento de código **es** que no requiere que el archivo completo se almacene en memoria en ningún momento.
>
> También **deberías** estar alerta a cuando **se mezclan** tipos incompatibles en el examen. ¿**Ves** por qué lo siguiente no **compila**?
>
> ```Java
> Files.readAllLines(Path.of("birds.txt"))
>     .filter(s -> s.length()> 2)
>     .forEach(System.out::println);
> ```
>
> El método `readAllLines()` **devuelve** un `List`, no un `Stream`, así que el método `filter()` no **está** disponible.

### Combinando con newBufferedReader() y newBufferedWriter()

A veces **necesitas** mezclar flujos de E/S y NIO.2. Convenientemente, `Files` **incluye** dos métodos auxiliares para obtener flujos de E/S.

```Java
private void copyPath(Path input, Path output) throws IOException {
	try (var reader = Files.newBufferedReader(input); var writer = Files.newBufferedWriter(output)) {
		String line = null;
        while ((line = reader.readLine()) != null) {
            writer.write(line);
            writer.newLine();
        } } }
```

**Puedes** envolver constructores de flujos de E/S para producir el mismo efecto, aunque es mucho más fácil usar el método de fábrica. El primer método, `newBufferedReader()`, **lee** el archivo especificado en la ubicación del `Path` usando un objeto `BufferedReader`.

### Repasando los métodos comunes de lectura y escritura

La Tabla 14.8 **repasa** los métodos públicos comunes de los flujos de E/S que **deberías conocer** para leer y escribir. También **incluimos** `close()` y `flush()`, ya que se usan al realizar estas acciones. La Tabla 14.9 **hace** lo mismo con los métodos públicos comunes de lectura y escritura de NIO.2.

**TABLA 14.8** Métodos de instancia comunes de lectura y escritura de E/S

| **Clase** | **Método** | **Descripción** |
|---|---|---|
| Todos los flujos de entrada | `int read()` | Lee un solo byte o devuelve -1 si no hay bytes disponibles. |
| `InputStream`<br>`Reader` | `int read(byte[] b)`<br>`int read(char[] c)` | Lee valores en el búfer y devuelve el número de bytes o caracteres leídos. |
| `InputStream`<br>`Reader` | `int read(byte[] b, int offset, int length)`<br>`int read(char[] c, int offset, int length)` | Lee hasta length valores en el búfer a partir de la posición offset y devuelve el número de bytes o caracteres leídos. |
| Todos los flujos de salida | `void write(int b)` | Escribe un solo byte. |
| `OutputStream`<br>`Writer` | `void write(byte[] b)`<br>`void write(char[] c)` | Escribe un arreglo de valores en el flujo. |
| `OutputStream`<br>`Writer` | `void write(byte[] b, int offset, int length)`<br>`void write(char[] c, int offset, int length)` | Escribe length valores del arreglo en el flujo, empezando por el índice offset. |
| `InputStream` | `byte[] readAllBytes()` | Lee datos en bytes. |
| `BufferedReader` | `String readLine()` | Lee una línea de datos. |
| `Writer` | `void write(String line)` | Escribe una línea de datos. |
| `BufferedWriter` | `void newLine()` | Escribe una línea nueva. |
| Todos los flujos de salida | `void flush()` | Vuelca los datos con búfer a través del flujo. |
| Todos los flujos | `void close()` | Cierra el flujo y libera los recursos. |

**TABLA 14.9** Métodos estáticos comunes de lectura y escritura de `Files` (NIO.2)

| **Método** | **Descripción** |
|---|---|
| `byte[] readAllBytes(Path path)` | Lee todos los datos como bytes |
| `String readString(Path path)` | Lee todos los datos en un `String` |
| `List<String> readAllLines(Path path)` | Lee todos los datos en un `List` |
| `Stream<String> lines(Path path)` | Lee datos de forma perezosa |
| `void write(Path path, byte[] bytes)` | Escribe un arreglo de bytes |
| `void writeString(Path path, String string)` | Escribe un `String` |
| `void write(Path path, List<String> list)` | Escribe una lista de líneas (técnicamente, un `Iterable` de `CharSequence`, pero no necesitas saberlo para el examen) |
