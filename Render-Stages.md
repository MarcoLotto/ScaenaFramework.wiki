Los Render Stages son las piezas con la que se forma un Render Pipeline. Estas permiten, a partir de información de entrada (geometría o imágenes, que pueden ser tomadas de una escena, provistas por el usuario, o provenientes de otro stage) generar información de salida (imágenes de salida). Tener en cuanta que si bien existen varios stages creados en Scaena, está pensado para que usuarios avanzados del framework puedan crear sus propios stages.

Si bien en el apartado de ***Render Pipeline*** se vio ejemplos de uso de render stages en un pipeline, aquí veremos algunos ejemplos mas avanzados.

### Creación de un GeometryForwardStage
Un forward geometry stage es aquel toma como entrada una escena con geometría e iluminación, y la renderiza todo en un único shader. Esto tiene la ventaja de consumir poca memoria y bus de video en almacenamiento y transferencia de datos, pero tiene la desventaja de que a cada elemento de la escena se le aplicarán todas las luces, incluso cuando haya otros objetos tapándolos. Es bastante aconsejable si se desea utilizar la aplicación en dispositivos móviles que cuentan con características técnicas limitadas.

Como la carga de este tipo de stage ya se vió en profundidad en el apartado de ***Render Pipeline***, nos limitaremos a ver como crear un GeometryForwardStage y no así como cargarlo en el pipeline.
```
ForwardGeometryStage* ExamplePipelineBuilder::getGeometryForwardStage(UIController* uiController, Scene* scene, RenderPipelineWithGeometryAndBackWrite* pipeline){
	vec2 size = uiController->getScreenSize();
	ForwardGeometryStage* geometryStage = new ForwardGeometryStage(size.x, size.y, false);
	geometryStage->setScene(scene);
	scene->getLightingManager()->getShadowManager()->setRenderPipeline(pipeline);
	return geometryStage;
}
```
Se observa que necesita una escena para tomar los datos de renderizado, y el uiController para acceder a los datos de resolución de pantalla. Este método, será utilizado en los siguientes apartados por lo que es conveniente tenerlo claro.

### Configuración de Render Pipeline para Bloom Stage
Bloom Stage permite, dada una imagen, resaltar sus pixels con mayor iluminación, dejando intactos los demás. Es decir, a los pixels que tienen una función luma mayor a un threshold (la función luma es una función para aproximar a como los humanos vemos la intensidad de iluminación) los tomamos en una imagen separada, le aplicamos un blur (efecto de difuminación o efecto borroso) a la misma y la volvemos a aplicar sobre la imagen original. Esto genera un efecto muy usado en el cine en el cual al estar en un ambiente oscuro y que haya una luz muy potente en una zona de la escena, esta parezca mezclarse con los puntos cercanos.

La configuración de un pipeline con este stage sería la siguiente:
```
// Configuro el render pipeline
RenderPipelineWithGeometryAndBackWrite* renderPipelineImp = new RenderPipelineWithGeometryAndBackWrite();

// Inicializamos una etapa de geometria forward
ForwardGeometryStage* geometryStage = getGeometryForwardStage(uiController, scene, renderPipelineImp);

// Inicializamos una etapa de bloom (sobre-exposicion de luz)
vec2 size = uiController->getScreenSize();
BloomStage* bloomStage = new BloomStage(geometryStage, size.x, size.y, 8.0f);
bloomStage->setLumThreshold(0.7f);

// Asignamos los stage al pipeline
renderPipelineImp->addGeometryStage(geometryStage);
renderPipelineImp->addAfterGeometry(bloomStage);

// Terminado el pipeline, lo mando a cargar
renderPipelineImp->updatePipelineScheme(); 
```
Donde se puede observar que se instancia un ***BloomStage***, se lo alimenta con el stage de geometría (es decir, el resultado de ese stage, ira a parar a este) y se le indica la ***intensidad de blur*** y el ***lum threshold*** que hablamos anteriormente. Luego se lo carga como un ***after geometry stage*** al pipeline.
Notar que como el bloomStage es el último stage agregado al pipeline, la salida de este es la que se verá en pantalla.

### Configuración de un Render Pipeline para BlurStage y UserInterfaceStage
Anteriormente se mostró como cargar un pipeline para solamente una etapa de geometría y un stage de bloom. Ahora veremos como se puede configurar un pipeline para cargar dos BackWrite stages. Para esto utilizaremos como ejemplo los stages de Blur (difuminación de pixels cercanos a partir de una imagen de entrada) y el stage de User Inteface, el cual renderiza toda la interfaz de usuario sobre una imagen. 
El código para realizar esto sería el siguiente:
``` 
// Configuro el render pipeline
RenderPipelineWithGeometryAndBackWrite* renderPipelineImp = new RenderPipelineWithGeometryAndBackWrite();

// Inicializamos una etapa de geometria forward
ForwardGeometryStage* geometryStage = getGeometryForwardStage(uiController, scene, renderPipelineImp);

// Instaciamos una etapa de blur para aplicar sobre la imagen de geometria final
vec2 size = uiController->getScreenSize();
BlurStage* blurStage = new BlurStage(geometryStage, size.x, size.y, 8.0f);
	
// Instanciamos una etapa de renderizado de UI para mostrar arriba de todo la interfaz de usuario
UserInterfaceStage* userInterfaceStage = new UserInterfaceStage(blurStage, size.x, size.y);
userInterfaceStage->setUiController(uiController);

// Asignamos los stages al pipeline
renderPipelineImp->addGeometryStage(geometryStage);
renderPipelineImp->addAfterGeometry(blurStage);
renderPipelineImp->addAfterGeometry(userInterfaceStage);

// Terminado el pipeline, lo mando a cargar
renderPipelineImp->updatePipelineScheme(); 
```
Lo que finalmente veremos en pantalla, será la escena pero con un efecto de blur (borroso o vidrio mojado) sobre la misma, y encima de eso toda la interfaz de usuario contenida en el uiController (mas sobre esto en el apartado de ***Interfaz de usuario***). Las entradas del blur stage son simplemente el stage anterior (geometry stage), y la intensidad del blur (en este caso 8.0f). La entradas del UserInterfaceStage son, el stage anterior (blur stage), las dimensiones de pantalla y el uiController que contiene la información de toda la interfaz de usuario.

Notar que en el ejemplo anterior, tambié se podría haber hecho a la inversa, y que el BlurStage dependiera de UserInterfaceStage (y a su vez este del geometry stage). En ese caso primero se generaría la escena en una imagen, luego sobre esta se aplicaría la interfaz de usuario y por último a eso el efecto de blur. Por lo tanto veríamos la escena y la interfaz de usuario con efecto borroso. Lo que se debería cambiar en este caso sería lo siguiente:
```
// Creamos primero la interfaz de usuario y de damos como dependencia la etapa de geometria
UserInterfaceStage* userInterfaceStage = new UserInterfaceStage(geometryStage, size.x, size.y);
userInterfaceStage->setUiController(uiController);

// Ahora creamos la etapa de blur pero con user interface como entrada
BlurStage* blurStage = new BlurStage(userInterfaceStage, size.x, size.y, 8.0f);

// Intercambiamos los stages de blur y user interface
renderPipelineImp->addGeometryStage(geometryStage);
renderPipelineImp->addAfterGeometry(userInterfaceStage);
renderPipelineImp->addAfterGeometry(blurStage);
```

### Configuración de Render Pipeline para GeometryDeferredStage
Previamente mencionamos las caracteristicas del GeometryForwardStage, el cual utilizaba una técnica de renderizado denominada Forward Shading (renderizado de geometría e iluminación ocurren a la vez en un mismo shader). Mencionamos que tenia como ventaja un menor costo de memoria y de ancho de bus de video en transferencia de datos, generalmente escasos en dispositivos móviles, pero que también tenía la desventaja de que todos los objetos eran iluminados independientemente de si luego eran tapados por otros objetos. Eso pone la una limitación a la hora de hacer escenas muy grandes o de poner una gran cantidad de luces. 

Una alternativa a esa técnica es el Deferred Shading. Esta técnica consiste en dos etapas, una etapa de geometría, la cual toma la geometría y la desglosa en una serie de imágenes (imagen de profundidad a la cámara, normales, color difuso y materiales), que luego serán las entradas de una segunda etapa, la etapa de iluminación. Esta última etapa tomará las imágenes y con esos datos calculará la iluminación y generará la imagen final. Notar que solo se está aplicando iluminación a aquellos pixels que finalmente se verán en la imagen final.
Otra gran ventaja de este método, es que al separar la etapa de iluminación, podemos generar diversos algoritmos de iluminación sin preocuparnos por la geometría (existen algoritmos de iluminación desde muy simples hasta muy complejos).
La desventaja es un mayor consumo de memoria y ancho de bus de video por el desglose y transporte de la metadata generada.

A continuación podemos ver como se crea la etapa de geometría con este stage:
```
DeferredGeometryStage* ExamplePipelineBuilder::getGeometryDeferredStage(UIController* uiController, Scene* scene, RenderPipelineWithGeometryAndBackWrite* pipeline){
	vec2 size = uiController->getScreenSize();
	DeferredGeometryStage* geometryStage = new DeferredGeometryStage(size.x, size.y);
	geometryStage->setScene(scene); 
	scene->getLightingManager()->getShadowManager()->setRenderPipeline(pipeline);
	return geometryStage;
}
```
Notar que la creación del stage de geometría es bastante análogo al stage del GeometryForwardStage.

Ahora veremos como utilizar este nuevo stage en la configuración del pipeline:
```
// Configuro el render pipeline
RenderPipelineWithGeometryAndBackWrite* renderPipelineImp = new RenderPipelineWithGeometryAndBackWrite();

// Creamos una etapa de deferred geometry shading (la iluminación ocurre por separado de la geometria)
DeferredGeometryStage* geometryStage = getGeometryDeferredStage(uiController, scene, renderPipelineImp);

// Ahora creamos una etapa de iluminacion
vec2 size = uiController->getScreenSize();
PhongLightingStage* lightingStage = new PhongLightingStage(geometryStage, size.x, size.y);
lightingStage->setScene(scene);

// Cargamos las etapas al pipeline (geometria e iluminacion ocurren en diferentes etapas)
renderPipelineImp->addGeometryStage(geometryStage);
renderPipelineImp->addAfterGeometry(lightingStage);
	
// Terminado el pipeline, lo mando a cargar
renderPipelineImp->updatePipelineScheme();  
```
En el ejemplo anterior podemos ver que en el caso del deferred stage, es necesario instanciar una etapa de iluminación. Esta etapa de iluminación será ***PhongLightingStage*** pero podría implementarse cualquier otro método con facilidad ya que no está acoplado a la geometría.
En resumen, simplemente creamos el GeometryDeferredStage, luego la etapa de iluminación con PhongLightingStage dándole como dependencia la etapa de geometría, el tamaño de pantalla y la escena para conseguir las luces y la agregamos como ***after geometry stage***. 

### Configuración de Render Pipeline con DepthOfFieldStage
El depth of field es un efecto en el cual el blur se aplica a medida que la geometría se aleja del punto de visión de la cámara (o a la inversa, depende como se configure). Es decir, objetos o puntos cercanos los veremos con normalidad, mientras que los mas lejanos los veremos cada vez mas borrosos. Este es un efecto que queda muy bien visualmente y nos permite disminuir detalles en la lejanía sin que sea tan notorio, mejorando así la performance.
Notar que para aplicar este stage ***es necesario utilizar un Deferred Stage*** ya que utiliza metadata generada por este. Además por la implementación de este stage, solo puede utilizarse en ***PC's*** que sean capaces de correr ***OpengGL 4.0 o superior*** (porque se utilizan subrutinas por el momento, que es un añadido de esta versión de openGL).

Como la configuración de pipeline es análoga a todos los ejemplos anteriores, nos limitaremos a mostrar únicamente la creación de este stage en particular.
```
DepthOfFieldStage* ExamplePipelineBuilder::getFarDepthofFieldStage(DeferredGeometryStage* geometryStage, BackBufferWriterStage* lastStage, vec2 size){
	DepthOfFieldStage* depthOfFieldStage = new DepthOfFieldStage(geometryStage, lastStage, size.x, size.y, 5.0f, 7.0f, false);
	depthOfFieldStage->setBlurFalloff(1.0f);
	return depthOfFieldStage;
}
```
Esto nos devolverá un DepthOfFieldStage el cual ***aplicará blur a la distancia***. Tener en cuenta que debe agregarse al pipeline como un ***after geometry stage***. Se puede apreciar que se le debe indicar cual es la etapa de geometría, también cual es el último stage aplicado, el tamaño de pantalla, el factor de blur, la distancia focal a la cual comenzará a aplicarse el blur y por último un indicador de si se quiere hacer blur en la cercanía (true) o el la lejanía (false).
Por ultimo opcionalmente se puede definir un blur falloff. Este es el factor de decaimiento del blur (es decir que tan rápido llegara el blur a su máximo una vez alcanzado depthAtBlurStart).

Para mayor claridad, dejamos la firma del constructor de este stage:
```
DepthOfFieldStage(GeometryStage* geometryStage, BackBufferWriterStage* previousStage, int imageWidth, int imageHeight, float blurFactor, float depthAtBlurStart, bool blurToFront);
```	
Si se quiere hacer que el depth of field se aplique a objetos cercanos debe modificarse el último parámetro de la firma (blurToFront) a true (ejemplo de esto en ExampleProject).

