Una escena es una entidad abstracta la cual contiene un manager de objetos, un manager de luces y una cámara activa.

Se puede acceder al manager de luces con el método **getObjectManager()** y al manager de luces con **getLightingManager()**, mientras que la camara activa se setea con **setCurrentCamera(Camara* camera)**.

Una vez por frame (idealmente) debe llamarse al método **update()** de la escena para actualizar todo su contenido. Este comando se propagará a través de todos sus objetos y luces. El método update sería por ejemplo para que un objeto auto contenido en la escena rote y se mueva de manera fluida o para que una luz que deba moverse se mueva de manera fluida (por ejemplo una luz de un camión de policía la cual gira o se prende y se apaga). Si este método se ejecuta menos de lo necesario, la animación puede parece brusca o trabada.

Además del método update, debe ejecutarse otro método una vez por frame. Es método es **render()**, el cual se encarga de dibujar todos los objetos de la escena y sus luces desde el punto de vista de la cámara actual. Este comando también se propaga por todos los objetos de la escena para que cada objeto se dibuje en pantalla. 

Por defecto al crear una escena esta ya se crea con un **ObjectManager** y un **LightingManager** instanciados, pero no así con una cámara. Por lo que un ejemplo básico de inicialización de una escena sería el siguiente:

```
// Creamos una camara en primera persona
CamaraPrimeraPersona camera;
camera.setRotationPitch(-90.0f);
camera.setRotationYaw(180.0f);
camera.setEyePosition(vec3(0.0f, 0.0f, 1.0f));

// Creamos una escena vacia y le asignamos la camara
Scene* scene = new Scene();
scene->setCurrentCamera(&camera);
```

Luego en cada frame debería ejecutarse algo como:

```
camera.update();
scene.update();
scene.render();
```

Con esto se renderizará la escena es todos frames (vacía en este caso).

Si quisiéramos ahora agregar objetos a la escena, podríamos hacer algo como esto (en la etapa de incialización):

`scene->getObjectManager(myObject);`

Esto agregará el objeto myObject a la escena y lo renderizará cuando esta lo haga (ver el apartado de ***Objetos*** para aprender a crear objetos).

Luego, también también debemos agregar luces a la escena para que esta tenga sentido (de lo contrario se vería todo negro por la falta de iluminación). Para esto podemos hacer lo siguiente (en la etapa de inicialización):

`scene->getLightingManager()->setPointLight(vec3(0f), vec3(1f, 0f, 0f);`

Esto agregará a la escena una luz puntal totalmente roja ubicada en el punto origen de la escena (para mas sobre iluminación consultar el apartado de ***Iluminación***).

Existe también otra forma mas directa de realizar todo esto. Esto es con los archivo de definiciones de escena. Estos archivo se tratan en un apartado particular, ***Archivos de escena y objetos***, pero básicamente son archivos que definen las caracteristicas de una escena, como los objetos que están contenidos en ella y las luces entre otras cosas. Si contamos con un archivo de escena, toda una escena completa puede cargarse con un simple comando:

`Scene* scene = SceneLoader::loadFromXmlFile("Definitions/Scenes/scene.xml");`

Eso nos devuelve una instancia de una escena, totalmente cargada, simplemente faltandole asignar la cámara activa.

Otras características de una escena es que poseen un nombre y la habilidad de clonarse con el método ***Scene* Clone(Scene* sceneToClone)***, el cual nos devolverá una copia de la escena (copiando también todos sus objetos y luces). 
