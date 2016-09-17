Los Render Stages son las piezas con la que se forma un Render Pipeline. Estas permiten, a partir de información de entrada (geometría o imágenes, que pueden ser tomadas de una escena, provistas por el usuario, o provenientes de otro stage) generar información de salida (imágenes de salida).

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

### Configuración de render pipeline para bloom stage
Bloom Stage permite, dada una imagen, resaltar sus pixels con mayor iluminación, dejando intactos los demás. Es decir, a los pixels que tienen una función luma mayor a un threshold (la función luma es una función para aproximar a como los humanos vemos la intensidad de iluminación) los tomamos en una imagen separada, le aplicamos un blur (efecto de difuminación o efecto borroso) a la misma y la volvemos a aplicar sobre la imagen original. Esto genera un efecto muy usado en el cine en el cual al estar en un ambiente oscuro y que haya una luz muy potente en una zona de la escena, esta parezca mezclarse con los puntos cercanos.

Para configurar un pipeline con estas caracteristicas utilizamos lo siguiente:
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

