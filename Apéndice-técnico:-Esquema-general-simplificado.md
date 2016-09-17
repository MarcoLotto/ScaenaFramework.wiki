Se puede observar a continuación una simplificación del sistema funcionando en conjunto.
Para una explicación más en detalle, consultar el diseño de cada módulo más abajo en este apéndice.

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/General.png)

En él se observa como una una escena contiene un conjunto de luces y objetos, que estos últimos a su vez contienen modelos o mesh. Estos mesh tienen recursos, los cuales podrían contener texturas. Una escena tiene además un punto de vista, la cual está definida en base a una cámara.
Una vez definida la escena, se define un render stage a utilizar y se carga la escena en él (render stage de geometría, pueden colocarse más render stages aparte de este). El stage utiliza GLSLPrograms que son los Shaders (programas que corren en la GPU) y OutputResources que no son más que texturas de entrada y salida de cada stage de donde se tomarán datos y guardarán resultados. Estos stages se cargan en un RenderPipeline, el cual realizará el procesos de renderizado de la imagen final. 
Por último, el programa corre a partir de un punto de entrada o entry point, el cual debe extender de la clase ConnectorImplementation, el cual le dará la interfaz necesaria para adaptarse a cualquiera de las plataformas disponibles en el framework.
