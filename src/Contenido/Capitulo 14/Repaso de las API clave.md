La Tabla 14.13 **enumera** las API clave que **necesitas conocer** para el examen. Sabemos que algunas de las clases **se parecen** entre sí. **Necesitas conocer** esta tabla muy bien antes de **presentar** el examen.

**TABLA 14.13** APIs clave

| **Clase** | **Propósito** |
|---|---|
| `File` | Representación de E/S (_I/O_) de una ubicación en el sistema de archivos |
| `Files` | Métodos auxiliares para trabajar con `Path` |
| `Path` | Representación de E/S NIO.2 de una ubicación en el sistema de archivos |
| `Paths` | Contiene métodos de fábrica para obtener `Path` |
| `InputStream` | Superclase para leer archivos basados en bytes |
| `OutputStream` | Superclase para escribir archivos basados en bytes |
| `Reader` | Superclase para leer archivos basados en caracteres |
| `Writer` | Superclase para escribir archivos basados en caracteres |

Además, la siguiente imagen **muestra** todas las clases de streams (_stream_) de E/S con las que **deberías familiarizarte** para el examen, con excepción de los streams de filtro. `FilterInputStream` y `FilterOutputStream` **son** superclases de alto nivel que **filtran** o transforman datos. Rara vez **se usan** directamente.

![[Diagrama de clases de streams de E-S.svg]]

`InputStreamReader` y `OutputStreamWriter` **son** increíblemente convenientes y también **son** únicos por **ser** las únicas clases de streams de E/S que **tienen** tanto `InputStream`/`OutputStream` como `Reader`/`Writer` en su nombre.
