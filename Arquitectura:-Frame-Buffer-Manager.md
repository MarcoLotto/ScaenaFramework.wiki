Hemos dicho que un RenderStage recibe recursos de entrada (como OutputResources provenientes de otros stages o información de geometría de la escena) y realizando operaciones se consiguen uno o más OutputResources de salida. Ahora, ¿cómo es que se consigue esto?

Es aquí que entran en juego los Framebuffers. OpenGL define los Framebuffers como una serie de buffers que pueden usarse como destino de un render. OpenGL implementa el default framebuffer, que tiene como destino la pantalla y los Framebuffer Objects (FBO) que tienen como destino una textura en memoria. Los FBO se referencian por medio de un id numérico (OpenGL funciona como una maquina de estados finitos).
Es así que en el framework del presente trabajo, se creará la clase FrameBuffer para dos cosas, la primera poder utilizar los FBO como objetos y no como un id numérico al que se le aplican operaciones, y la segunda para abstraernos de OpenGL y permitir que otras APIs se adapten al mismo modelo.

Por otro lado, queremos que el manejo de FrameBuffers sea lo más óptimo y rápido posible, por lo que se creará un FrameBufferManager al cual se le informe qué requerimientos debería tener nuestro framebuffer y el manager le entregará uno.

La estructura básica del FrameBufferManager será:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/FrameBufferManager1.png)

Nótese como al manager se le solicita un FrameBufferRequest con las características del framebuffer, y dentro de este uno o más TextureRequest con las características que queremos que tengan nuestras texturas de salida sobre las cuales haremos el render.

Para finalizar, se muestra un diagrama de secuencia ejemplificando como es el proceso de obtención de un FrameBuffer en un RenderStage utilizando el FrameBufferManager:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/FrameBufferManager2.png)
 
