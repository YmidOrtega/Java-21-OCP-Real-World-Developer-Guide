Ahora que ya **hemos dejado** de lado lo básico, **pasemos** a los flujos de E/S (_stream_), que **son** mucho más interesantes. En esta sección, **mostramos** cómo usar los flujos de E/S para leer y escribir datos. Las siglas E/S (_I/O_) **se refieren** a la naturaleza de cómo **se accede** a los datos: ya sea leyendo los datos de un recurso (entrada) o escribiendo los datos en un recurso (salida).

> **Nota:** Cuando **nos referimos** a los flujos de E/S en este capítulo, **lo hacemos** con los que **se encuentran** en la API `java.io`. Si solo **decimos** "flujos", **nos referimos** a los del Capítulo 10. ¡Estamos de acuerdo en que la nomenclatura **puede ser** un poco confusa!

### Comprendiendo los fundamentos de los flujos de E/S

El contenido de un archivo puede **accederse** o **escribirse** mediante un flujo de E/S, que **es** una lista de elementos de datos presentados secuencialmente. Un flujo de E/S puede **concebirse** como un flujo de agua largo y casi interminable en el que los datos **se presentan** una onda a la vez.

Nosotros **ilustramos** este principio en la siguiente imagen. El flujo de E/S es tan grande que, una vez que **empezamos** a leerlo, no **tenemos** idea de dónde **está** el principio o el final. Solo **tenemos** un puntero a nuestra posición actual en el flujo y **leemos** datos un bloque a la vez.

![[Representación visual de un stream de E-S.svg]]

Cada tipo de flujo de E/S **segmenta** los datos en una onda o bloque de manera particular. Por ejemplo, algunas clases de flujo de E/S **leen o escriben** datos como bytes individuales. Otras clases leen o escriben caracteres individuales o cadenas de caracteres. Además, algunas clases **leen o escriben** grupos más grandes de bytes o caracteres de una vez, específicamente las que **llevan** la palabra `Buffered` (_buffer_) en su nombre.

> **Nota:** Aunque la API `java.io` **está llena** de flujos de E/S que **manejan** caracteres, cadenas, grupos de bytes y demás, casi todos **se construyen** sobre la lectura o escritura de un byte individual o un array de bytes a la vez. Los flujos de E/S de alto nivel **existen** tanto por comodidad como por rendimiento.

Aunque los flujos de E/S **se usan** comúnmente con E/S de archivos, **se emplean** de manera más general para manejar la lectura y la escritura de cualquier fuente de datos secuencial. Por ejemplo, **podrías** construir una aplicación Java que **envíe** datos a un sitio web mediante un flujo de salida y lea el resultado a través de un flujo de entrada.

> **Los flujos de E/S pueden ser enormes**
>
> Cuando **escribas** código en el que no sepas cuál será el tamaño del flujo de E/S en tiempo de ejecución, **puede ser** útil visualizar el flujo de E/S como tan grande que todos los datos que contiene no **podrían** caber en la memoria. Por ejemplo, un archivo de 1 TB no **podría** almacenarse por completo en la memoria en la mayoría de los sistemas informáticos (al momento en que **se escribe** este proyecto). El archivo aún puede leerse y escribirse por un programa con muy poca memoria, ya que el flujo de E/S **permite** que la aplicación se centre solo en una pequeña porción del flujo total en un momento dado.

### Aprendiendo la nomenclatura de los flujos de E/S

La API `java.io` **proporciona** numerosas clases para crear, acceder y manipular flujos de E/S: tantas que **tienden** a abrumar a muchos desarrolladores Java novatos. ¡**Mantén la calma!** **Repasamos** las principales diferencias entre cada clase de flujo de E/S y te **mostramos** cómo distinguirlas.

Incluso si **te encuentras** en el examen con un flujo de E/S particular que **no reconozcas**, el nombre del flujo **suele darte** suficiente información para entender exactamente qué **hace**.

El objetivo de esta sección **es** familiarizarte con la terminología común y las convenciones de nombres que **se usan** con los flujos de E/S. No **te preocupes** si no reconozcas los nombres de clase de flujo particulares que se usan en esta sección o su función; **cubrimos** cómo **usarlos** en detalle en este capítulo.

#### Almacenando datos como bytes

Los datos **se almacenan** en un sistema de archivos (y en memoria) como un 0 o un 1, llamado bit. Como **resulta** muy difícil para los humanos leer o escribir datos que **son** solo 0s y 1s, **se agrupan** en un conjunto de 8 bits, llamado byte.

¿Y el tipo primitivo `byte` de Java? Como **aprenderás** más adelante, cuando **usamos** flujos de E/S, los valores **suelen** leerse o escribirse usando valores y arrays de bytes.

#### Flujos de bytes frente a flujos de caracteres

La API `java.io` **define** dos conjuntos de clases de flujo de E/S para leer y escribir flujos de E/S: flujos de E/S de bytes y flujos de E/S de caracteres. **Usamos** ambos tipos de flujos de E/S a lo largo de este capítulo.

#### Diferencias entre los flujos de E/S de bytes y de caracteres

- Los flujos de E/S de bytes **leen o escriben** datos binarios (0s y 1s) y **tienen** nombres de clase que **terminan** en `InputStream` u `OutputStream`.
- Los flujos de E/S de caracteres **leen o escriben** datos de texto y **tienen** nombres de clase que **terminan** en `Reader` o `Writer`.

La API **incluye** frecuentemente clases similares tanto para flujos de E/S de bytes como de caracteres, como `FileInputStream` y `FileReader`. La diferencia entre las dos clases **se basa** en cómo **se leen** o **se escriben** los bytes. **Es importante recordar** que, aunque los flujos de E/S de caracteres **no contienen** la palabra `Stream` en su nombre de clase, **siguen siendo** flujos de E/S. El uso de `Reader`/`Writer` en el nombre **sirve** solo para distinguirlos de los flujos de bytes.

> **Nota:** A lo largo del capítulo, **nos referimos** tanto a `InputStream` como a `Reader` como flujos de entrada, y **nos referimos** tanto a `OutputStream` como a `Writer` como flujos de salida.

Los flujos de E/S de bytes **se usan** principalmente para trabajar con datos binarios, como una imagen o un archivo ejecutable, mientras que los flujos de E/S de caracteres **se usan** para trabajar con archivos de texto. Por ejemplo, **puedes** usar una clase `Writer` para **escribir** un valor `String` en un archivo sin tener que **preocuparte** necesariamente por la codificación de caracteres subyacente del archivo.

La codificación de caracteres **determina** cómo **se codifican** y **se almacenan** los caracteres en bytes en un flujo de E/S y luego se releen o se descifran como caracteres. Aunque **puede sonar** simple, Java **soporta** una gran variedad de codificaciones de caracteres, que van desde las que pueden usar un byte para caracteres latinos —`UTF-8` y `ASCII`, por ejemplo— hasta las que usan dos o más bytes por carácter, como `UTF-16`. Para el examen, no **necesitas memorizar** las codificaciones de caracteres, pero **deberías estar** familiarizado con los nombres.

> **Codificación de caracteres en Java**
>
> En Java, la codificación de caracteres **puede especificarse** usando la clase `Charset` pasando un valor de nombre al método estático `Charset.forName()`, como en los siguientes ejemplos:
>
> ```Java
> Charset usAsciiCharset = Charset.forName("US-ASCII");
> Charset utf8Charset = Charset.forName("UTF-8");
> Charset utf16Charset = Charset.forName("UTF-16");
> ```
>
> Java **soporta** numerosas codificaciones de caracteres, cada una **especificada** por un valor de nombre estándar diferente.

#### Flujos de entrada frente a flujos de salida

La mayoría de las clases `InputStream` **tienen** una clase `OutputStream` correspondiente, y viceversa. Por ejemplo, la clase `FileOutputStream` **escribe** datos que pueden **leerse** con un `FileInputStream`. Si **comprendes** las características de una clase de flujo de entrada o de salida particular, **deberías saber** de forma natural qué **hace** su clase complementaria.

De ello **se deduce** que la mayoría de las clases `Reader` **tienen** una clase `Writer` correspondiente. Por ejemplo, la clase `FileWriter` **escribe** datos que pueden **leerse** con un `FileReader`.

**Hay** algunas excepciones a esta regla. Para el examen, **deberías saber** que `PrintWriter` no **tiene** una clase `PrintReader` acompañante. Del mismo modo, `PrintStream` **es** un `OutputStream` que no **tiene** una clase `InputStream` correspondiente. Tampoco **tiene** `Output` en su nombre. **Discutimos** estas clases más adelante en este capítulo.

#### Flujos de bajo nivel frente a flujos de alto nivel

Otra manera de **familiarizarte** con la API `java.io` **es** **segmentando** los flujos de E/S en flujos de bajo nivel y de alto nivel.

Un flujo de bajo nivel **conecta** directamente con la fuente de los datos, como un archivo, un array o un `String`. Los flujos de E/S de bajo nivel **procesan** los datos o recursos sin procesar y **se accede** a ellos de manera directa y sin filtrar. Por ejemplo, `FileInputStream` **es** una clase que **lee** datos de archivo un byte a la vez.

Alternativamente, un flujo de alto nivel **se construye** sobre otro flujo de E/S usando envoltura (_wrapping_). La envoltura **es** el proceso por el cual una instancia **se pasa** al constructor de otra clase, y las operaciones sobre la instancia resultante **se filtran** y aplican a la instancia original. Por ejemplo, **echa un vistazo** a los objetos `FileReader` y `BufferedReader` en el siguiente código de ejemplo:

```Java
try (var br = new BufferedReader(new FileReader("zoo-data.txt"))) {
   System.out.println(br.readLine());
}
```

En este ejemplo, `FileReader` **es** el flujo de E/S de bajo nivel, mientras que `BufferedReader` **es** el flujo de E/S de alto nivel que **toma** un `FileReader` como entrada. Muchas operaciones sobre el flujo de alto nivel **pasan** como operaciones al flujo de E/S subyacente de bajo nivel, como `read()` u `close()`. Otras operaciones **sobrescriben** o añaden funcionalidad nueva a los métodos del flujo de bajo nivel. El flujo de E/S de alto nivel **puede añadir** métodos nuevos, como `readLine()`, así como mejoras de rendimiento para leer y filtrar los datos de bajo nivel.

Los flujos de E/S de alto nivel también **pueden tomar** otros flujos de E/S de alto nivel como entrada. Por ejemplo, aunque el siguiente código **pueda parecer** un poco extraño al principio, el estilo de **envolver** un flujo de E/S **es** bastante común en la práctica:

```Java
try (var ois = new ObjectInputStream(
      new BufferedInputStream(
         new FileInputStream("zoo-data.ser")))) {
   System.out.print(ois.readObject());
}
```

En este ejemplo, el `FileInputStream` de bajo nivel **interactúa** directamente con el archivo, el cual **se envuelve** con un `BufferedInputStream` de alto nivel para **mejorar** el rendimiento. Finalmente, todo el objeto se envuelve con otro flujo de alto nivel, `ObjectInputStream`, que **nos permite** interpretar los datos como un objeto Java.

Para el examen, las únicas clases de flujo de bajo nivel con las que **debes estar** familiarizado **son** las que **operan** con archivos. El resto de las clases de flujo no abstractas **son** todas flujos de alto nivel.

#### Clases base de los flujos

La biblioteca `java.io` **define** cuatro clases abstractas que **son** las padre de todas las clases de flujo de E/S definidas dentro de la API: `InputStream`, `OutputStream`, `Reader` y `Writer`.

Los constructores de los flujos de E/S de alto nivel **suelen tomar** una referencia a la clase abstracta. Por ejemplo, `BufferedWriter` **toma** un objeto `Writer` como entrada, lo que **le permite** aceptar cualquier subclase de `Writer`.

Un área común en la que al examen **le gusta** **jugar** trucos **es** mezclar y combinar clases de flujo de E/S que no **son compatibles** entre sí. Por ejemplo, **echa un vistazo** a cada uno de los siguientes ejemplos a ver si **puedes determinar** por qué no **compilan**:

```Java
new BufferedInputStream(new FileReader("z.txt"));      // NO SE COMPILA
new BufferedWriter(new FileOutputStream("z.txt"));     // NO SE COMPILA
new ObjectInputStream( new FileOutputStream("z.txt")); // NO SE COMPILA
new BufferedInputStream(new InputStream());            // NO SE COMPILA
```

Los dos primeros ejemplos no **compilan** porque **mezclan** clases `Reader`/`Writer` con clases `InputStream`/`OutputStream`, respectivamente. El tercer ejemplo no compila porque estamos mezclando un `OutputStream` con un `InputStream`. Aunque **es posible** leer datos de un `InputStream` y escribirlos en un `OutputStream`, envolver el flujo de E/S no es la manera de **hacerlo**. Como **verás** más adelante en este capítulo, los datos **deben copiarse**. Finalmente, el último ejemplo no compila porque `InputStream` **es** una clase abstracta y, por lo tanto, no **puedes crear** una instancia de ella.

Como **vimos** con los flujos de entrada frente a salida, **hay** algunas excepciones. `InputStreamReader` **es** un `Reader` que toma un `InputStream`, mientras que `OutputStreamWriter` **es** un `Writer` que toma un `OutputStream`. Aunque **es poco probable** que aparezcan en el examen, estas clases de conveniencia **te permiten convertir** un tipo de flujo en otro, y por eso tienen ambos tipos en sus nombres. La clase `PrintWriter` también **es** especial en que puede tomar un `OutputStream` o un `Writer`. **Cubriremos** `PrintWriter` más adelante en el capítulo.

#### Descifrando los nombres de las clases de E/S

**Presta mucha atención** al nombre de la clase de E/S en el examen, ya que **descifrarlo** **suele darte** pistas de contexto sobre qué **hace** la clase. Por ejemplo, sin necesidad de buscarlo, debería quedar claro que `FileReader` **es** una clase que **lee** datos de un archivo como caracteres o cadenas. Además, `ObjectOutputStream` suena a una clase que **escribe** datos de objetos en un flujo de bytes.

La Tabla 14.6 **enumera** las clases abstractas base de las que **heredan** todos los flujos de E/S.

**TABLA 14.6** Clases abstractas base de flujo de `java.io`

| **Nombre de la clase** | **Descripción** |
|---|---|
| `InputStream` | Clase abstracta para todos los flujos de E/S de entrada de bytes |
| `OutputStream` | Clase abstracta para todos los flujos de E/S de salida de bytes |
| `Reader` | Clase abstracta para todos los flujos de E/S de entrada de caracteres |
| `Writer` | Clase abstracta para todos los flujos de E/S de salida de caracteres |

La Tabla 14.7 **enumera** los flujos de E/S concretos con los que **deberías estar** familiarizado para el examen. **Observa** que la mayor parte de la información sobre cada flujo de E/S, como si es un flujo de entrada o de salida o si **accede** a los datos usando bytes o caracteres, puede **descifrarse** solo con el nombre.

**TABLA 14.7** Clases concretas de flujo de E/S de `java.io`

| **Nombre de la clase** | **Nivel bajo/alto** | **Descripción** |
|---|---|---|
| `FileInputStream` | Bajo | Lee datos de archivo como bytes |
| `FileOutputStream` | Bajo | Escribe datos de archivo como bytes |
| `FileReader` | Bajo | Lee datos de archivo como caracteres |
| `FileWriter` | Bajo | Escribe datos de archivo como caracteres |
| `BufferedInputStream` | Alto | Lee datos de bytes del `InputStream` existente de manera búfer, lo que mejora la eficiencia y el rendimiento |
| `BufferedOutputStream` | Alto | Escribe datos de bytes en el `OutputStream` existente de manera búfer, lo que mejora la eficiencia y el rendimiento |
| `BufferedReader` | Alto | Lee datos de caracteres del `Reader` existente de manera búfer, lo que mejora la eficiencia y el rendimiento |
| `BufferedWriter` | Alto | Escribe datos de caracteres en el `Writer` existente de manera búfer, lo que mejora la eficiencia y el rendimiento |
| `ObjectInputStream` | Alto | Deserializa tipos de datos primitivos de Java y grafos de objetos Java desde un `InputStream` existente |
| `ObjectOutputStream` | Alto | Serializa tipos de datos primitivos de Java y grafos de objetos Java en un `OutputStream` existente |
| `PrintStream` | Alto | Escribe representaciones formateadas de objetos Java en un flujo binario |
| `PrintWriter` | Alto | Escribe representaciones formateadas de objetos Java en un flujo de caracteres |

**Mantén** a mano las Tablas 14.6 y 14.7 mientras **aprendes** más sobre los flujos de E/S en este capítulo. **Discutimos** estos con más detalle, **incluyendo** un ejemplo de cada uno.
