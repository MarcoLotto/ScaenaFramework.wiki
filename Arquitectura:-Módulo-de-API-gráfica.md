![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/Api.png)

El módulo de API gráfica, consiste en armar el esqueleto inicial del proyecto y construir las clases que permitirán que el framework sea independiente del API gráfica a utilizar, por lo que podría adaptarse a una gran cantidad de dispositivos.
Para el alcance de este trabajo, se implementará para OpenGL 4.2, OpenGL ES 2 y OpenGL ES 3. Con estas implementaciones se cubre gran parte del mercado de aplicaciones (funcionará en dispositivos como los Iphone más antiguos que el 6, gracias a OpenGL ES 2) y se aprovechará aquellos dispositivos que soporten OpenGL ES 3 (Como Iphone 6 y superiores o Android 4.3 y superiores dependiendo del fabricante). A su vez en PC se hará uso de OpenGL 4.2.

Para lograr esta abstracción de APIs gráficas se hará uso de un patrón strategy, creando una clase abstracta GraphicDevice que defina la firma de todos los métodos a los que se puede acceder al API.
Luego se extenderá de esta clase y se implementarán los métodos en cada implementación particular (OpenglDevice, OpenglES2Device, OpenglES3Device). Esto quizás parezca simple, pero es una gran cantidad de métodos y su implementación en cada versión no es tan directa como podría parecer.

OpenglConstantCatalog, sigue la misma línea de diseño que GraphicDevice, pero en este caso define constantes que son utilizadas para setear parámetros del API.

Por otro lado, la otra estructura que se debe diferenciar es la de los GLSLPrograms. En programación gráfica se utilizan programas llamados Shaders que se compilan y ejecutan en la GPU.
Desde el programa que corre en la CPU debe indicarse a la GPU que parámetros enviarle a los Shaders, así como enviar el contenido mismo del Shader y otras opciones. Esto se modela en el siguiente esquema:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/Api2.png)

Al igual que como ocurría con el API, en este caso también se diferencia por implementación, decidiendo en tiempo de ejecución cuál de ellas utilizar. 
GLSLProgram es una clase que hereda de GLSLProgramInterface y que a su vez delega toda su responsabilidad en la implementación elegida. De esta forma el usuario final ve únicamente un GLSLProgram y no una implementación particular.

El proceso de creación de un programa nuevo de Shader consiste en primero crear el programa en sí en los archivos correspondientes (usualmente un programa de vértices y otro de fragmentos, pero podría variar), luego crear una clase que extienda de GLSLProgram. En ella se indicará la ruta de los archivos del Shader, se definirán los GLSLUniforms a utilizar en el programa (son los datos enviados al programa de Shader en cada render) y se realizarán los cálculos y preprocesamiento necesario para enviar los valores de los uniforms a la GPU. Con estas únicas dos acciones, ya es posible generar un nuevo programa de Shader y utilizarlo, por lo que el sistema soporta que usuarios más avanzados realicen con facilidad este tipo de acciones (usuarios menos avanzados contarán con packs de Shaders más usuales para su uso). 
