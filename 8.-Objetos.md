En Scaena, un Object u objeto es toda entidad física en el mundo (es decir que es visible en pantalla y tiene sus transformaciones en la escena) que contiene una referencia a un modelo o mesh y puede tener además lógica propia de negocio.

Es decir, supongamos que queremos tener cinco autos en nuestra escena, y queremos que cada auto tenga la capacidad de prender y apagar sus luces, avanzar hacia adelante y hacia atrás, etc). En estas condiciones, lo que precisaremos serán cinco instancias del objeto ***Auto*** el cual contendrá un mesh del auto (o de cada parte del auto), así como su id de objeto propio. Cada instancia tendrá ademas sus propias transformaciones. Esto podría modelarse con algo así:

_Auto.h_
```
class Auto : public Object {
    Auto(string id) : Object(id){}

    void turnLightsOn();
    void turnLightsOff();

    void goForward();
    void goBackward();
};
```
Esta clase agrega justamente comportamiento a la clase Object, es decir, es una entidad física en el mundo, porque por ser un Object tiene un Mesh asociado y transformaciones, pero también tiene lógica particular de negocio (por ejemplo, puede prender o apagar sus luces, ya que el objeto puede contener luces, podría moverse hacia adelante y hacia atrás, e incluso hacer girar sus ruedas ya que tenemos acceso al Mesh del objeto).

Luego a este objeto podríamos instanciarlo y cargarlo de la siguiente manera:
```
Auto* auto = new Auto("auto1");
ObjectFactory.loadObjectFromFile(auto1, "Definitions/Objects/auto.xml");
```
Con esto instanciaríamos un auto con todo el comportamiento de la clase Auto y le cargaríamos toda la información a partir de un archivo de definición de objeto. Otra forma de hacer esto, pero sin utilizar archivos de objeto seria:
```
Mesh* carMesh = MeshFactory.createMeshFromFile("Modelos/auto.smf");
Auto* auto = new Auto("auto1");
auto->setMesh(carMesh);

ObjectLight* carLight = new ObjectLight();
carLight->setLocalPosition(vec3(1.5f, 0f, 0f));
carLight->setDirection(vect3(1f, 0f, 0f));
carLight->setLightType(LIGHT_TYPE_SPOT);
carLight->setSpotFactor(4.0f);
carLight->setIntensity(vec3(0.6f, 0.5f, 0.5f)); 
auto->addLight(carLight);
```
En el código anterior, primero cargamos el Mesh o modelo del auto de un Scaena Model File (smf), y luego se lo asignamos a la instancia del auto. Luego creamos una ObjectLight de tipo spot para las luces del auto y se la asignamos al mismo. Si bien este método es totalmente válido y muy útil en ciertas ocasiones, utilizando el método del archivo de definición de objeto es mucho mas simple y mas fácil de cambiar si surgiesen cambios.   

Además a un Object se le puede cambiar su posición, rotación y/o escala accediendo a su Transformation (instanciada junto con el Object) de la siguiente manera:
```
Transformation* carTransformation = auto->getTransformation(); 
carTransformation->setPosition(vec3(2.0f, 0.0f, 0.0f);
carTransformation->setRotation(vec3(0f, 0f, 90.0f);
carTransformation->setScale(vec3(1.0f));
```
Una Transformation es una entidad que mantiene las transformaciones de cualquier elemento físico que acepte transformaciones. Tiene la ventaja de optimizar cálculos para que se las matrices de transformaciones se calculen solo cuando es necesario.

### ObjectManager
Para acceder a los objetos de una escena se debe utilizar un ObjectManager. Esta entidad viene instanciada con todas las escenas, por lo que se puede acceder a ella de la siguiente manera:

`ObjectManager* objectManager = scene->getObjectManager();`

Luego esta entidad nos permite agregar objetos nuevos a la escena, borrar los ya existentes o recuperar instancias de los objetos de la escena por id de objeto o índice.

Para agregar un objeto a la escena podemos utilizar el siguiente método de ObjectManager:

`int addObject(Object* object)`

Este método nos devuelve un indice o posición para poder recuperar rápidamente la instancia del objeto.
Para recuperar instancias de un objeto por medio de este índice (esta operación es computacionalmente rápida, de orden 1) utilizamos:

`Object* getObjectByPosition(int positionInContainer)`

Este indice o posición en el container se puede conseguir también de dos maneras:
* ***Utilizando el id del objeto:*** `int getPositionByObjectId(string id)`
* ***Utilizando la instancia del objeto:*** `int getPositionByObject(Object* object)`
En donde la mas utilizada es la primera, ya que la segunda es un poco redundante en la mayoría de los casos. Tener en cuenta que estas dos últimas operaciones son mas costosas computacionalmente que getObjectByPosition().

Podemos además remover (no borrar físicamente) objetos de la escena utilizando:
```
void removeObject(Object* object)
o bien
Object* removeObject(int positionInContainer)
```
En donde la primera le pasamos por parámetro la instancia del objeto a remover de la escena y en la segunda su indice o posición (y nos devuelve la instancia del objeto removido).
 











 