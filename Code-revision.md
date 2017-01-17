[..Back](https://github.com/Degryll/ZBE/wiki)

General:  
- Comentario de Copyright.  
- Las guardas #define están bien escritas.  
- Los includes necesarios.  
- Las clases y sus interfaces tiene comentarios doxygen.  
- La llave que cierra `namespace zbe {` será `}  // namespace zbe`.  
- Tiene un test asociado.
- Todo test está en su espacio de nombre.

Errores comunes:  
- Empareja new con delete.  
- Verificar que en la clase base, el destructor es virtual (ecpp #7).  

Buenas prácticas:  
- Todo return no vacio, su devolución va entre `()`.  
- Utilizar const siempre que se pueda (ecpp #2).  
- En los constructores, la lista de inicializadores contiene todos los atributos (ecpp #4).  
- Los operadores de asignación devuelven una referencia a *this (ecpp #10).  
- Si ves un casting, pide explicaciones.
- Cuidado con las funciones inline, especialmente las implicitamente inline.

------------------------------------------------------------------------

General:  
- Comentario de Copyright:
  Se espera que al principio de cada fichero de código haya un comentario similar al siguiente:

>    /**  
>     * Copyright 2012 Batis Degryll Ludo  
>     * @file filename.h/cpp  
>     * @since YYYY-MM-DD date of creation  
>     * @date YYYY-MM-DD date of last modification  
>     * @author author  
>     * @brief Brief description of the file content.  
>     */

- Las guardas #define están bien escritas:
  Tienen la ruta completa desde `ZBE_`
  Todo en mayusculas  
  Las 3 guardas iguales (no olvidar el comentario final

- Los includes necesarios:
  Que no sobre ningun include y que no falte, puede darse el caso de que compile correctamente pero falte un include, el tipico que falta suele ser `<cstdint>` que define uint64. Prestar atención a mayúsculas y minúsculas.

  Los includes tiene cierto orden:
  - Asociado (el .h del .cpp)
  - Biblioteca estandar (`<cstdio>`)
  - Bibliotecas externas (`<gl.h>`)
  - Ficheros propios (`"zbe.h"`)

- Las clases y sus interfaces tiene comentarios doxygen

- La llave que cierra `namespace zbe {` será `}  // namespace zbe`.

- Tiene un test asociado:
  Si se define algo más que una constante o una interfaz, ha de haber un test.
  Puede darse el caso que el test no coincida en nombre con el fichero
  por ejemplo cuando un test comprueba varias clases, en tal caso, 
  añadir un comentario que lo indique.

  Por ejemplo, si el fichero se llama `MiClase`, se espera que el test esté en `MiClaseTest.cpp`.
  Puede darse el caso de que una clase se pruebe en más de un test, el manager de eventos de tiempo
  se prueba individualmente en su propio test (`TimeEventManagerTest.cpp`) pero también en conjunto con
  El resto de generators y handlers, en cuyo caso habrá que comentar todos los test en los que se prueba
  (incluido el `TimeEventManagerTest.cpp`).

- Todo test tiene su espacio de nombre para evitar colisiones en las clases auxiliares que se crean.

Errores comunes:  
- Empareja new con delete:
  Si en el código hay un `new`, busca el `delete` correspondiente y viceversa.
  Si se usa `new[]` se usará `delete[]`.
  Preguntar por la idoneidad de usar `shared_ptr`.

- Verificar que en la clase base, el destructor es virtual (ecpp #7).
  Si la clase a analizar hereda de otra, asegurarse que esa otra
  tiene el destructor virtual.
  Si una clase tiene funciones virtuales, su destructor es virtual.

Buenas prácticas:  
- Todo return no vacio, su devolución va entre `()`.

- Utilizar `const` siempre que se pueda (ecpp #2).

- En los constructores, la lista de inicializadores contiene todos los atributos (ecpp #4).

- Los operadores de asignación devuelven una referencia a `*this` (ecpp #10).
  Las funciones `operator=`, `operator+=`, etc... devuelven una referencia
  a la clase:

      MyClass& operator=(const Mayclass& rhs) {... return (*this);}

- Si ves un casting, pide explicaciones.

- Cuidado con las funciones inline, especialmente las implicitamente inline.
  
  Las funciones declaradas dentro de `class name { ... };` son declaradas inline implicitamente.
  Solo funciones sencillas tipo getters y setters. Cuidado con los constructores y destructores aparentemente vacios (no lo están). Ante dudas, pide explicaciones.

[..Back](https://github.com/Degryll/ZBE/wiki)