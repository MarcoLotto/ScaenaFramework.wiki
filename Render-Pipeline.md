El render pipeline se podría decir que es el corazón de Scaena. Este es el que arma la secuencia de pasos desde que la geometría se envía a renderizar hasta que la imagen final se muestra en pantalla.
Para clarificar esto vamos a ver un ejemplo. 

Supongamos que la escena representa una habitación y que nosotros estamos viendo a través de los ojos de una persona que utiliza anteojos. Con los anteojos puestos, podemos ver la escena en su totalidad con normalidad, pero al quitarnos los mismos, comenzamos a ver toda la habitación borrosa.
Si nuestro problema es ver de lejos, entonces veremos borroso a medida que los objetos se alejan de nuestro punto de visión, pero los veremos con normalidad a los que están cerca.
Si la habitación estuviese a oscuras y luego nos encienden luces muy brillantes, podríamos además estar cegados por la luz.

Si bien este ejemplo parece muy extraño, representa muchas de las situaciones en donde se puede aplicar distintos render pipelines. Un pipeline se compone de ***Render Stages***. Cada render stage aplica un nuevo filtro a la imagen o geometría.
Existen por ejemplo, render stages de blur (efecto borroso sobre una imagen), bloom (sensibilidad a la luz), depth of field (blur afectado por la distancia focal a los objetos), SSAO (Screen Space Ambient Occlussion), User Interface (despliega la interfaz de usuario sobre una imagen), iluminación (cuando se utiliza técnicas de Deferred Shading), etc.

Cada render stage toma como entrada una o mas imágenes o escena con geometría, y devuelve una o más imágenes. Estas imágenes luego podrán alimentar a otros render stages, o bien, si no hay mas render stages, alimentar a la imagen final mostrada en pantalla.

### Ciclo de vida de un Render Pipeline
El pipeline se encargará de renderizar en pantalla la imagen final, pero para eso, hay que realizar su inicialización y su ciclo de rendering. 

Primero debemos declarar el puntero al render pipeline:

`RenderPipeline* renderPipeline;`

Luego en la etapa de inicialización, instanciamos el pipeline que querramos:
'''
RenderPipelineWithGeometryAndBackWrite* renderPipelineImp = new RenderPipelineWithGeometryAndBackWrite();
renderPipeline = renderPipelineImp;
'''
Existen varios tipos de implementaciones de pipelines, variando entre ellas en que tipos de stages se pueden colocar en determinado orden en el pipeline, pero ***RenderPipelineWithGeometryAndBackWrite*** es claramente el más común (también se pueden crear otros si se desea). Esta implementación de pipeline permite colocar un stage que tenga como entrada geometría, y poner stages con imágenes como entrada antes del stage de geometría o posterior a este (la cantidad que queramos). Para la configuración del pipeline, utilizaremos la instancia de renderPipelineImp. 

Luego de esta inicialización, podemos agregar los stages, teniendo en este caso tres posibilidades:
```
void addBeforeGeometry(BackBufferWriterStage* stage);
void addGeometryStage(GeometryStage* stage);
void addAfterGeometry(BackBufferWriterStage* stage);
```
Como se puede observar, se puede agregar stages que solo tengan entradas/salidas de imágenes (BackBufferWriter) antes de la etapa de geometría o posterior a esta.
Luego de hacer un cambio en el pipeline, debe llamarse al siguiente método del mismo para hacer efectivo los cambios:

`void updatePipelineScheme();`

En este punto ya tenemos configurado nuestro pipeline, solo falta anclarlo al ciclo de render. Para esto, dentro del método ***OnRender()*** de myWindow, colocamos la invocación al render del pipeline:
```
void myWindow::OnRender(){
renderPipeline->render();
}
```
Con esto ya tendremos nuestro pipeline funcionando (si tuviese stages asignados). Ahora veremos ejemplos de Render Stages que pueden agregarse al pipilene.

### Creando un Render Pipeline básico
Empezaremos creando un ejemplo muy sencillo pero concreto de pipeline, el cual contendrá solo el renderizado de la escena a partir de geometría de entrada. El método que se utilizará para el renderizado será ***Forward shading*** el cual consiste en que el el mismo shader se computa tanto las posiciones de la geometría, como los materiales, como la iluminación, por lo que al render stage de forward shading le entrará una escena con geometría y como salida generará la imagen final iluminada y con materiales.
Vamos a ver como realizar esto:
```
// Configuramos el render pipeline
RenderPipelineWithGeometryAndBackWrite* renderPipelineImp = new RenderPipelineWithGeometryAndBackWrite();

// Inicializamos una etapa de geometria forward
ForwardGeometryStage* geometryStage = getGeometryForwardStage(uiController, scene, renderPipelineImp);
	
// Asignamos los stage al pipeline
renderPipelineImp->addGeometryStage(geometryStage);

// Terminado el pipeline, enviamos a que los cambios se hagan efectivos
renderPipelineImp->updatePipelineScheme();  
```
Notar que estamos getGeometryForwardStage requiere de un uiController y una escena, la cual le debemos proveer (ver ExampleProject dentro del repositorio para mas información).

En cuanto al método getGeometryForwardStage, devuelve una instancia de un ForwardStage a partir de una escena (y un controllador de UI para las dimensiones de pantalla) y su implementación sería la siguiente:
```
ForwardGeometryStage* ExamplePipelineBuilder::getGeometryForwardStage(UIController* uiController, Scene* scene, RenderPipelineWithGeometryAndBackWrite* pipeline){
	vec2 size = uiController->getScreenSize();
	ForwardGeometryStage* geometryStage = new ForwardGeometryStage(size.x, size.y, false);
	geometryStage->setScene(scene); 
	scene->getLightingManager()->getShadowManager()->setRenderPipeline(pipeline);
	return geometryStage;
}
```
Esto es toda la configuración necesaria para este pipeline básico (no nos olvidemos de anclar el pipeline al ciclo de rendering). 


