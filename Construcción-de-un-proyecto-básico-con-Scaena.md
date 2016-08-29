Nota: Todo lo referido en este documento puede verse funcionando en el proyecto _ExampleProject_ de este repositorio.

### Bases de un proyecto
El punto de entrada de todo proyecto que utilice Scaena, es una clase llamada myWindow (el .h debe llamarse también myWindow.h) que debe heredar de WindowConnector. 

WindowConnector es el punto de comunicación con el dispositivo que correr la aplicación. Declara métodos para hacer update de la pantalla, realizar actualizaciones de los eventos de nuestros programas, detectar eventos del mouse, teclado y touch, conseguir la hora del sistema, etc.

Dentro de nuestra clase myWindow, extendiendo de WindowConnector podemos implementar cuales queramos de estas clases y anclar en ellas el comportamiento que queramos.

### Ciclo de vida de la aplicación
El ciclo de vida básico de la aplicación sería:

***Inicialización:*** Al construirse la clase myWindow se debe (como mínimo):
* Inicializar el Logguer: ```Logger::getInstance("./generalLog.txt", "./errorLog.txt", true, true, true)```
* Inicializar el GraphicDevice: ```GraphicDevice::getInstance()->initiate()```
* Definir el color con que se limpia la pantalla: ```GraphicDevice::getInstance()->clearColor(0.0f, 0.0f, 0.0f, 0.0f)```
* Definir que se utilizará checkeo de Depth en los objetos (si no se utiliza esto los objetos se dibujaran un en frente de otro por su orden de dibujado y no por su posición en el mundo): ```GraphicDevice::getInstance()->enableMode(GraphicDevice::getInstance()->getConstantCatalog()->getDepthTestFlag())```
* Inicializar la User Interface: ```this->uiController = new UIController()```

***Resize de pantalla:*** Se debe implementar el método ***OnResize(int width, int heigth)*** originalmente definido en WindowConnector, el cual será invocado por el framework cuando cambie el tamaño de la pantalla. Aquí como minimo se deben realizar las siguientes acciones:
* Definirle al device el tamaño del viewport: ```GraphicDevice::getInstance()->setViewport(0, 0, w, h)```
* Definirle al controlador de user interface el tamaño de pantalla: ```this->uiController->setScreenSize(vec2(w, h))```
* Generar el pipeline de renderizado: (Mas sobre este apartado en "Como armar un Render Pipeline")
* Setear la perspectiva de la camara: ```camara.setPerspective(45.0f, (float(w)/float(h)), 0.1f, 1000.0f)```

***Update en cada frame:*** Se debe implementar el método ***OnUpdate()*** en myWindow, el cual el framework lo ejecutará una vez por frame. En este método debe ejecutarse tareas de actualización, no de renderizado. 
Algo que debe ejecutarse si o si en este método es la actualización de la interfaz de usuario. Esto es: ```this->uiController->update()```

Luego lo demás que se ponga en este método puede variar de implementación en implementación, per algunos elementos comunes son por ejemplo, de contarse con una escena, puede ejecutarse ```scene->update()``` para actualizar todos los objetos de la escena, y de contarse con una cámara activa, puede ejecutarse ```camara.update()``` entre otras cosas.

***Renderizado:*** Se debe implementar el método ***OnRender()*** en myWindow, el cual el framework lo ejecutará una vez por frame. En este método solo debe ejecutarse tareas de renderizado (es decir dibujado en pantalla).
Si bien en este método puede ejecutarse cualquier tarea de renderizado que se desee, la verdad es que si se cuenta con un Render Pipeline, lo mas probable es que lo único que se ejecute sea: ```renderPipeline->render()``` _(Ver los documentos de Render Pipeline para mas información)_.

***User Input:*** Scaena permite reconocer múltiples tipos de entradas como por teclado, mouse y touch (incluido multitouch). Para los casos mas usuales, con las entradas por teclado y mouse será suficiente (ya que Android e IOS responden al mouse event con el touch), pero si la aplicación necesita información mas precisa de los toques en dispositivos móviles (como tiempos de toque o información de multitouch) entonces se puede implementar el método ***OnTouchEvent()***. Para eventos de mouse y teclado existen por ejemplo ***OnMouseUp()*** y ***OnKeyUp()*** respectivamente.










 


