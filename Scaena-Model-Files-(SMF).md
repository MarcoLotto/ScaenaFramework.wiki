Existen dos formas de crear geometría, una es haciéndolo manualmente desde el código, definiendo vértice por vértice, mientras que la otra es crearla mediante un programa de modelado 3D como por ejemplo 3D Studio Max o Blender. 
En este ultimo caso (de crear la geometría con un programa de modelado), podemos por exportarla en diferentes formatos. En el caso de 3D Studio Max por ejemplo, la exportaríamos en ***FBX*** (formato propietario de Autodesk). El problema con este formato es que, si bien podríamos cargarlo desde Scaena, al ser de código cerrado estaríamos dependiendo de las plataformas soportadas por el plugin del mismo (y en el caso de FBX, no soporta hasta la fecha Linux o Android). Para evitar esta limitación y poder construir nuestras aplicaciones en cualquier plataforma es que no se permitirá cargar archivos FBX ni ningún otro formato propietario en Scaena, si no que se utilizará un formato de archivo propio. Este formato será el ***SMF*** (Scaena Model File). En el se incluirá toda la información de geometría, normales, texturas, bones y animaciones que tiene cualquier formato propietario, solo que con una ventaja, es de código abierto y compila junto con Scaena de forma nativa. 
¿Como se puede construir un archivo ***SMF*** a partir de un ***FBX***? Con el Model Converter.

### Model Converter
El Model Converter es una aplicación que se encuentra en este mismo repositorio de Scaena y que tiene como finalidad tomar un archivo ***FBX*** y transformarlo en ***SMF*** para que Scaena pueda hacer uso del mismo.
Lo único que hay que hacer es abrir su ejecutable, indicarle cuando se solicita la ruta al archivo FBX a convertir y listo, el Model Converter hará el resto. Esto dejará en la misma carpeta del archivo FBX un archivo con el mismo nombre pero con extensión SMF.

### Características de los SMF
Los Scaena Model Files son en si archivos XML que contienen tags para cada propiedad de los meshes, pero fueron optimizados para ocupar los menos posible y para cargar lo mas rápido posible. Esto fue posible gracias a que guardan su información de geometría (posiciones de vértices, normales, indices, tangentes, etc) en formato binario. Esto permite reducir muchísimo el tiempo de carga y tamaño, ya que las posiciones son en si únicamente números de punto flotante, por lo que no se necesitan todos lo caracteres de ASCII para representarlos.

### Como cargar un SMF en Scaena
Como se menciona en el apartado de ***Archivos de Objeto***, cada objeto declarado en estos archivos hace uso de un SMF. Al declarar el tag de Object, también se debe declarar la ruta del SMF que le corresponde. Por ejemplo:

`<Object id="ship" class="Object" meshPath="Modelos/shipModel.smf">`

Aquí vemos claramente que en el atributo ***meshPath*** se declara la ruta del SMF a cargar (siempre relativa al root del proyecto).

Otra forma de cargar SMF's es mediante la clase ***MeshFactory***. MeshFactory es un singleton que puede instanciarse cuando se desee con el método ***getInstance()***. Luego puede llamarse a método:

`Mesh* createMeshFromFile(string filename)`

Un ejemplo de crear el mismo mesh que con el archivo de objeto anterior es:

`Mesh* mesh = MeshFactory->getInstance()->createMeshFromFile("Modelos/shipModel.smf");`

