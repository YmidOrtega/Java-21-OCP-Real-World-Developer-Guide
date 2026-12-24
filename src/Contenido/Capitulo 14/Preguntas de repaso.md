Las respuestas a las preguntas de revisión del capítulo se encuentran en el Apéndice del libro.

**1.** ¿Qué clase sería la mejor para usar al leer un archivo binario en un objeto de Java?

- [ ] A. `BufferedStream`
- [ ] B. `FileReader`
- [ ] C. `ObjectInputStream`
- [ ] D. `ObjectReader`
- [ ] E. `ObjectOutputStream`
- [ ] F. `ObjectWriter`
- [ ] G. Ninguna de las anteriores

---

**2.** Suponiendo que `/` es el directorio raíz dentro del sistema de archivos, ¿cuáles de las siguientes afirmaciones son verdaderas? (Se deben seleccionar todas las opciones que apliquen.)

- [ ] A. `/home/parrot` es una ruta absoluta.
- [ ] B. `/home/parrot` es un directorio.
- [ ] C. `/home/parrot` es una ruta relativa.
- [ ] D. `new File("/home")` **lanzará** una excepción si `/home` no existe.
- [ ] E. `new File("/home").delete()` **lanzará** una excepción si `/home` no existe.
- [ ] F. Un `Reader` ofrece codificación de caracteres, lo que lo hace más útil al trabajar con datos `String` que un `InputStream`.
- [ ] G. Un `Reader` ofrece soporte multihilo, lo que lo hace más útil que un `InputStream`.

---

**3.** ¿Cuáles son los resultados posibles de ejecutar el siguiente código? (Se deben seleccionar todas las opciones que apliquen.)

```Java
  public static void main(String[] args) throws IOException {
     String line;
     var c = System.console();
     Writer w = c.writer();
     try (w) {
        if ((line = c.readLine("Enter your name: ")) != null)
           w.append(line);
         w.flush();
     }
  }
```

- [ ] A. El código se ejecuta, pero **no se imprime** nada.
- [ ] B. El código **imprime** lo que el usuario introdujo.
- [ ] C. El código se comporta igual si se elimina `throws IOException`.
- [ ] D. **Puede lanzarse** una excepción `NullPointerException`.
- [ ] E. **Siempre se lanzará** una excepción `NullPointerException`.
- [ ] F. **Nunca se lanzará** una excepción `NullPointerException`.
- [ ] G. El código **no compila**.

---

**4.** ¿Para qué valor de `path` enviado a este método **se garantiza** que el siguiente código **imprima** `Success`?

```Java
  public void removeBadFile(Path path) {
     if(Files.isDirectory(path))
        System.out.println(Files.deleteIfExists(path)
           ? "Success": "Try Again");
  }
```

- [ ] A. `path` hace referencia a un archivo normal en el sistema de archivos.
- [ ] B. `path` hace referencia a un enlace simbólico en el sistema de archivos.
- [ ] C. `path` hace referencia a un directorio vacío en el sistema de archivos.
- [ ] D. `path` hace referencia a un directorio con contenido en el sistema de archivos.
- [ ] E. `path` no hace referencia a un registro que exista dentro del sistema de archivos.
- [ ] F. El código **no compila**.

---

**5.** Suponiendo que el directorio `/animals` existe y está vacío, ¿cuál es el resultado de ejecutar el siguiente código?

```Java
  Path path = Path.of("/animals");
  try (var z = Files.walk(path)) {
     boolean b = z
        .filter((p,a) -> a.isDirectory() && !path.equals(p))
  // x
        .findFirst().isPresent(); // y
     System.out.print(b ? "No Sub": "Has Sub");
  }
```

- [ ] A. **Imprime** `No Sub`.
- [ ] B. **Imprime** `Has Sub`.
- [ ] C. El código **no compilará** a causa de la línea x.
- [ ] D. El código **no compilará** a causa de la línea y.
- [ ] E. La salida **no puede determinarse**.
- [ ] F. Produce un bucle infinito en tiempo de ejecución.

---

**6.** ¿Cuál sería el valor de `name` si la instancia de `Eagle` creada en el método `main()` se serializara y luego se deserializara?

```Java
  import java.io.Serializable;
  class Bird {
     protected transient String name;
     public void setName(String name) { this.name = name; }
     public String getName() { return name; }
     public Bird() {
        this.name = "Matt";
     }
  }
  public class Eagle extends Bird implements Serializable {
     { this.name = "Olivia"; }
     public Eagle() {
        this.name = "Bridget";
       }
       public static void main(String[] args) {
          var e = new Eagle();
          e.name = "Adeline";
       }
  }
```

- [ ] A. `Adeline`
- [ ] B. `Bridget`
- [ ] C. `Matt`
- [ ] D. `Olivia`
- [ ] E. `null`
- [ ] F. El código **no compila**.
- [ ] G. El código compila pero lanza una excepción en tiempo de ejecución.

---

**7.** Suponiendo que `/kang` existe como un enlace simbólico al directorio `/mammal/kangaroo` dentro del sistema de archivos, ¿cuáles de las siguientes afirmaciones son correctas acerca de este fragmento de código? (Se deben seleccionar todas las opciones que apliquen.)

```Java
  var path = Path.of("/kang");
  if(Files.isDirectory(path) && Files.isSymbolicLink(path))
     Files.createDirectory(path.resolve("joey"));
```

- [ ] A. **Siempre se creará** un directorio nuevo.
- [ ] B. **Puede crearse** un directorio nuevo.
- [ ] C. Si el código crea un directorio, este será accesible en `/kang/joey`.
- [ ] D. Si el código crea un directorio, este será accesible en `/mammal/joey`.
- [ ] E. El código **no compila**.
- [ ] F. El código compilará pero **siempre lanzará** una excepción en tiempo de ejecución.

---

**8.** Suponiendo que el archivo `/fox/food-schedule.csv` existe con el contenido especificado, ¿cuál es la salida esperada al llamar a `printData()`?

```Java
  /fox/food-schedule.csv
  6am,Breakfast
  9am,SecondBreakfast
  12pm,Lunch
  6pm,Dinner

  void printData(Path path) throws IOException {
     Files.readAllLines(path) // r1
        .flatMap(p -> Stream.of(p.split(","))) // r2
         .map(q -> q.toUpperCase()) // r3
         .forEach(System.out::println);
  }
```

- [ ] A. El código **no compilará** a causa de la línea r1.
- [ ] B. El código **no compilará** a causa de la línea r2.
- [ ] C. El código **no compilará** a causa de la línea r3.
- [ ] D. **Lanza** una excepción en tiempo de ejecución.
- [ ] E. **No imprime** nada en tiempo de ejecución.
- [ ] F. Ninguna de las anteriores.

---

**9.** Dado el siguiente método y los datos de `file1`, ¿cuáles de las siguientes afirmaciones son correctas? (Se deben seleccionar todas las opciones que apliquen.)

```Java
  // file1 data
  ABCDEF

  public void copyFile(File file1, File file2) throws
  Exception {
     var reader = new InputStreamReader(new
  FileInputStream(file1));
     try (var writer = new FileWriter(file2)) {
        char[] buffer = new char[5];
        while(reader.read(buffer) != -1) {
            writer.write(buffer);
            // n1
        }
     }
  }
```

- [ ] A. El código **no compila** porque `reader` no es un flujo con búfer.
- [ ] B. El código **no compila** porque `writer` no es un flujo con búfer.
- [ ] C. El contenido del archivo copiado es: `ABCDEF`
- [ ] D. El contenido del archivo copiado es: `ABCDEFBCDE`
- [ ] E. El contenido del archivo copiado **no puede determinarse**.
- [ ] F. Si verificamos `file2` en la línea n1 dentro del sistema de archivos después de cinco iteraciones del bucle `while`, **podría estar vacío**.
- [ ] G. Si verificamos `file2` en la línea n1 dentro del sistema de archivos después de cinco iteraciones, contendrá exactamente 50 caracteres.
- [ ] H. Este método contiene una fuga de recursos.

---

**10.** ¿Cuáles de las siguientes crean correctamente instancias de `Path`? (Se deben seleccionar todas las opciones que apliquen.)

- [ ] A. `new Path("jaguar.txt")`
- [ ] B. `Path.get("cats","lynx.txt")`
- [ ] C. `new java.io.File("tiger.txt").toPath()`
- [ ] D. `Paths.get("ocelot.txt")`
- [ ] E. `Path.of(".")`

---

**11.** ¿Qué clases permitirán que lo siguiente compile? (Se deben seleccionar todas las opciones que apliquen.)

```Java
   var is = new BufferedInputStream(new
   FileInputStream("z.txt"));
   InputStream wrapper = new
   ____________________________________________ (is);
   try (wrapper) {}
```

- [ ] A. `BufferedInputStream`
- [ ] B. `BufferedReader`
- [ ] C. `BufferedWriter`
- [ ] D. `FileInputStream`
- [ ] E. `ObjectInputStream`
- [ ] F. `ObjectOutputStream`
- [ ] G. Ninguna de las anteriores, ya que la primera línea **no compila**

---

**12.** ¿Cuál es el resultado de ejecutar el siguiente código? (Se deben seleccionar todas las opciones que apliquen.)

```Java
   4: var p = Path.of("sloth.schedule");
   5: var a = Files.readAttributes(p,
   BasicFileAttributes.class);
   6: Files.mkdir(p.resolve(".backup"));
   7: if(a.size()>0 && a.isDirectory()) {
   8:    a.setTimes(null,null,null);
   9: }
```

- [ ] A. Compila y se ejecuta sin problemas.
- [ ] B. El código **no compilará** a causa de la línea 5.
- [ ] C. El código **no compilará** a causa de la línea 6.
- [ ] D. El código **no compilará** a causa de la línea 7.
- [ ] E. El código **no compilará** a causa de la línea 8.
- [ ] F. Ninguno de los anteriores.

---

**13.** ¿Cuáles de las siguientes afirmaciones sobre la serialización en Java son verdaderas? (Se deben seleccionar todas las opciones que apliquen.)

- [ ] A. Todos los miembros de instancia no nulos de la clase deben ser serializables o estar marcados como `transient`.
- [ ] B. Los _records_ son serializables automáticamente.
- [ ] C. La serialización implica convertir datos en objetos de Java.
- [ ] D. `Serializable` es una interfaz funcional.
- [ ] E. La clase debe declarar una variable `static serialVersionUID`.
- [ ] F. La clase debe extender la clase `Serializable`.
- [ ] G. La clase debe implementar la interfaz `Serializable`.

---

**14.** ¿Cuál es la salida del siguiente código? (Se deben seleccionar las tres opciones que apliquen.)

```Java
   22: var p1 = Path.of("/zoo/./bear","../food.txt");
   23: p1.normalize().relativize(Path.of("/lion"));
   24: System.out.println(p1);
   25:
   26: var p2 = Path.of("/zoo/animals/bear/koala/food.txt");
   27: System.out.println(p2.subpath(1,3).getName(1));
   28:
   29: var p3 = Path.of("/pets/../cat.txt");
   30: var p4 = Path.of("./dog.txt");
   31: System.out.println(p4.resolve(p3));
```

- [ ] A. `../../lion`
- [ ] B. `/zoo/./bear/../food.txt`
- [ ] C. `animal`
- [ ] D. `bear`
- [ ] E. `/pets/../cat.txt`
- [ ] F. `/pets/../cat.txt/./dog.txt`

---

**15.** Suponiendo que el directorio de trabajo es `/weather` y que la ruta absoluta `/weather/winter/snow.dat` representa un archivo que existe dentro del sistema de archivos, ¿cuáles de las siguientes líneas de código **crean** un objeto que representa a dicho archivo? (Se deben seleccionar todas las opciones que apliquen.)

- [ ] A. `new File("/weather", "winter", "snow.dat")`
- [ ] B. `new File("/weather/winter/snow.dat")`
- [ ] C. `new File("/weather/winter", new File("snow.dat"))`
- [ ] D. `new File("weather", "/winter/snow.dat")`
- [ ] E. `new File(new File("/weather/winter"), "snow.dat")`
- [ ] F. `Path.of("/weather/winter/snow.dat").toFile()`
- [ ] G. Ninguna de las anteriores

---

**16.** Suponiendo que `zoo-data.txt` existe y no está vacío, ¿cuáles de las siguientes afirmaciones sobre el siguiente método son correctas? (Se deben seleccionar todas las opciones que apliquen.)

```Java
   private void echo() throws IOException {
      var o = new FileWriter("new-zoo.txt");
      try (var f = new FileReader("zoo-data.txt");
         var b = new BufferedReader(f); o) {

            o.write(b.readLine());
        }
        o.write("");
   }
```

- [ ] A. Cuando se ejecuta, el método **crea** un archivo nuevo con una línea de texto en él.
- [ ] B. Cuando se ejecuta, el método **crea** un archivo nuevo con dos líneas de texto en él.
- [ ] C. Cuando se ejecuta, el método **crea** un archivo nuevo con el mismo número de líneas que el archivo original.
- [ ] D. El método compilará pero producirá una excepción en tiempo de ejecución.
- [ ] E. El método **no compila**.
- [ ] F. El método usa clases de flujos de bytes.

---

**17.** ¿Cuáles de las siguientes son afirmaciones verdaderas? (Se deben seleccionar todas las opciones que apliquen.)

- [ ] A. NIO.2 incluye un método para eliminar un árbol de directorios completo.
- [ ] B. NIO.2 incluye un método para recorrer un árbol de directorios.
- [ ] C. NIO.2 incluye métodos que tienen en cuenta los enlaces simbólicos.
- [ ] D. `Files.readAttributes()` no puede acceder a atributos dependientes del sistema de archivos.
- [ ] E. `Files.readAttributes()` a menudo es más eficiente, ya que lee múltiples atributos en lugar de acceder a atributos individuales.
- [ ] F. `Files.readAttributes()` funciona con el objeto `File`.

---

**18.** Suponiendo que `reader` es un stream válido cuyos siguientes caracteres son `PEACOCKS`, ¿cuál de las siguientes afirmaciones sobre la salida del siguiente fragmento de código es verdadera?

```Java
   var sb = new StringBuilder();
   sb.append((char)reader.read());
   reader.mark(10);
   for(int i=0; i<2; i++) {
      sb.append((char)reader.read());
      reader.skip(2);
   }
   reader.reset();
   reader.skip(0);
   sb.append((char)reader.read());
   System.out.println(sb.toString());
```

- [ ] A. El código **puede imprimir** `PEAE`.
- [ ] B. El código **puede imprimir** `PEOA`.
- [ ] C. El código **puede imprimir** `PEOE`.
- [ ] D. El código **puede imprimir** `PEOS`.
- [ ] E. El código **siempre imprimirá** `PEAE`.
- [ ] F. El código **siempre imprimirá** `PEOA`.
- [ ] G. El código **siempre imprimirá** `PEOE`.
- [ ] H. El código **siempre imprimirá** `PEOS`.

---

**19.** Suponiendo que los directorios y archivos referenciados existen y no son enlaces simbólicos, ¿cuál es el resultado de ejecutar el siguiente código?

```Java
   var p1 =
   Path.of("/lizard",".").resolve(Path.of("walking.txt"));
   var p2 = new
   File("/lizard/././actions/../walking.txt").toPath();
   System.out.print(Files.isSameFile(p1,p2));
   System.out.print(" ");
   System.out.print(p1.equals(p2));
   System.out.print(" ");
   System.out.print(Files.mismatch(p1,p2));
```

- [ ] A. `true true -1`
- [ ] B. `true true 0`
- [ ] C. `true false -1`
- [ ] D. `true false 0`
- [ ] E. `false true -1`
- [ ] F. `false true 0`
- [ ] G. El código **no compila**.
- [ ] H. El resultado **no puede determinarse**.

---

**20.** Suponiendo que `monkey.txt` es un archivo que existe en el directorio de trabajo actual, ¿qué afirmación acerca del siguiente fragmento de código es correcta?

```Java
   Files.move(Path.of("monkey.txt"), Path.of("/animals"),
      StandardCopyOption.ATOMIC_MOVE);
```

- [ ] A. Si `/animals/monkey.txt` existe, **se sobrescribirá** en tiempo de ejecución.
- [ ] B. Si `/animals` existe como directorio vacío, `/animals/monkey.txt` será la nueva ubicación del archivo.
- [ ] C. Si la operación de mover se realiza correctamente y otro proceso está monitoreando el sistema de archivos, **no verá** un archivo incompleto en tiempo de ejecución.
- [ ] D. Ninguna de las anteriores.

---

**21.** Suponiendo que `/monkeys` existe como un directorio que contiene múltiples archivos, enlaces simbólicos y subdirectorios, ¿qué afirmación acerca del siguiente código es correcta?

```Java
   var f = Path.of("/monkeys");
   try (var m =
      Files.find(f, 0, (p,a) -> a.isSymbolicLink())) { // y1
         m.map(s -> s.toString())
            .collect(Collectors.toList())
            .stream()
            .filter(s -> s.toString().endsWith(".txt")) // y2
            .forEach(System.out::println);
   }
```

- [ ] A. **Imprimirá** todos los enlaces simbólicos del árbol de directorios que terminen en `.txt`.
- [ ] B. **Imprimirá** el destino de todos los enlaces simbólicos del directorio que terminen en `.txt`.
- [ ] C. **No imprimirá** nada.
- [ ] D. El código **no compilará** a causa de la línea y1.
- [ ] E. El código **no compilará** a causa de la línea y2.
- [ ] F. El código compila pero lanza una excepción en tiempo de ejecución.

---

**22.** ¿Cuáles de los siguientes campos serán `null` después de que una instancia de la clase creada en la línea 17 se serialice y luego se deserialice usando `ObjectOutputStream` y `ObjectInputStream`?

```Java
   1: import java.io.Serializable;
   2: import java.util.List;
   3: public class Zebra implements Serializable {
   4:    private transient String name = "George";
   5:    private static String birthPlace = "Africa";
   6:    private transient Integer age;
   7:    List<Zebra> friends = new java.util.ArrayList<>();
   8:    private Object stripes = new Object();
   9:    { age = 10;}
   10:   public Zebra() {
   11:      this.name = "Sophia";
   12:   }
   13:   static Zebra writeAndRead(Zebra z) {
   14:      // Implementation omitted
   15:      }
   16:      public static void main(String[] args) {
   17:          var zebra = new Zebra();
   18:          zebra = writeAndRead(zebra);
   19:      } }
```

- [ ] A. `age`
- [ ] B. `birthplace`
- [ ] C. `friends`
- [ ] D. `name`
- [ ] E. `stripes`
- [ ] F. El código **no compila**.
- [ ] G. El código compila pero lanza una excepción en tiempo de ejecución.

---

**23.** ¿Cuáles son algunos de los resultados posibles de ejecutar el siguiente código? (Se deben seleccionar todas las opciones que apliquen.)

```Java
   var x = Path.of("/animals/fluffy/..");
   Files.walk(x.toRealPath().getParent())      // u1
      .map(p -> p.toAbsolutePath().toString()) // u2
      .filter(s -> s.endsWith(".java"))
      .forEach(System.out::println);
```

- [ ] A. **Imprime** algunos archivos del directorio raíz.
- [ ] B. **Imprime** todos los archivos del directorio raíz.
- [ ] C. Se lanza `FileSystemLoopException` en tiempo de ejecución.
- [ ] D. Se lanza otra excepción en tiempo de ejecución.
- [ ] E. El código **no compilará** a causa de la línea u1.
- [ ] F. El código **no compilará** a causa de la línea u2.

---

**24.** Suponiendo que la instancia de origen pasada al siguiente método representa un archivo que existe, y suponiendo además que `/flip/sounds.txt` existe como archivo antes de ejecutar este método, ¿qué afirmación **copia** correctamente dicho archivo a la ruta especificada por `/flip/sounds.txt` cuando se ejecuta el método?

```Java
   void copyIntoFlipDirectory(Path source) throws IOException
   {
      var dolphinDir = Path.of("/flip");
      dolphinDir = Files.createDirectories(dolphinDir);
      var n = Path.of("sounds.txt");
      Files.copy(source,______________________________________
   ______);
   }
```

- [ ] A. `dolphinDir`
- [ ] B. `dolphinDir.resolve(n), StandardCopyOption.REPLACE_EXISTING`
- [ ] C. `dolphinDir, StandardCopyOption.REPLACE_EXISTING`
- [ ] D. `dolphinDir.resolve(n)`
- [ ] E. El método **no compila**, independientemente de lo que **se inserte** en el espacio en blanco.
- [ ] F. El método compila pero lanza una excepción en tiempo de ejecución, independientemente de lo que **se inserte** en el espacio en blanco.

---

**25.** Suponiendo que necesitas leer datos de texto de un archivo y quieres que la lectura tenga buen rendimiento en archivos grandes, ¿qué dos clases de stream de `java.io` se pueden encadenar para lograr de la mejor forma este resultado? (Se deben seleccionar las dos opciones que apliquen.)

- [ ] A. `BufferedInputStream`
- [ ] B. `BufferedReader`
- [ ] C. `FileInputStream`
- [ ] D. `FileReader`
- [ ] E. `PrintInputStream`
- [ ] F. `ObjectInputStream`
- [ ] G. `PrintReader`
