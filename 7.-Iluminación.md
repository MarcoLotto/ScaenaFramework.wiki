La iluminación es un componente esencial de toda escena. Nosotros somos capaces de distinguir los objetos a nuestro alrededor, justamente porque hay luz. Una buena iluminación puede hacer muy realista a una escena, mientras que una mala puede hacer ver a la escena como plana o antinatural.

En Scaena existen cuatro tipos diferentes de luces las cuales se pueden aplicar tanto a escenas como a objetos. En el caso de las escenas estas luces permanecerán estáticas salvo que se les aplique una transformación explicita, mientras que las luces aplicadas a los objetos se verán transformadas cuando el objeto sea transformado (trasladado, rotado, o escalado).

### Tipos de luces
* ***Puntuales:*** Las luces puntuales son aquellas que no tienen dirección, si no que son solo un punto en el espacio (tampoco tienen por tanto rotación ni escala, solo translación). Iluminarán todos los puntos a su alrededor en todas las direcciones y a mayor intensidad se le asigne, mas lejos iluminarán (por defecto, este tipo de iluminación pierde efecto al alejarse del punto de iluminación). Esta luz computa el factor de specular en los objetos que ilumina (el efecto simil a metal pulido).
* ***Puntuales difusas:*** Este tipo de luz es análoga a la puntual, con la diferencia de que no computa el factor de specular en los objetos que ilumina, si no que solo el factor difuso. Esto hace que los objetos que tienen valores de factor specular en su material no se aplique el mismo para esta luz. La ventaja de este tipo de luz frente a las puntuales comunes, es que son mucho mas baratas computacionalmente, y pueden quedar hasta mejor que las anteriores a la hora de simular iluminación ambiente como complemento a otras luces de la escena.
* ***Direccionales:*** Este tipo de luz es la mas barata computacionalmente de todas y simula por ejemplo la luz del sol. No tiene una posición en el espacio, si no que solo tiene una dirección e iluminará a todos los objetos de la escena. Tiene además una intensidad RGB pero a diferencia de las otras luces, la intensidad de esta no se ve afectada por la distancia a la misma (es decir no decrementa con la distancia del objeto a la luz).
* ***Spot:*** Este tipo de luz son las mas caras computacionalmente y simulan un foco de luz dirigido como por ejemplo el de una linterna. Quedan usualmente muy bien en las escenas y tienen una posición, una dirección, una intensidad y un factor que identifica el radio de apertura de la luz. 

### Agregando luces a la escena
Si bien el agregado de luces a una escena y a un objeto por medio de archivos de definición se trató en los apartados de ***Archivos de escena*** y ***Archivos de objeto*** respectivamente, aquí trataremos como agregar luces desde el código.
Como se menciona en el apartado de ***Escenas***, cada escena cuenta con un Lighting Manager ya instanciado, al cual podemos acceder como:

`LightingManager* lightingManager = scene->getLightingManager();`

Luego LightingManager tiene toda la información de las luces de la escena. Para agregar nuevas luces contamos con los siguientes métodos:
```
SceneLight* setPointLight(vec3 posicion, vec3 intensidad);
SceneLight* setPointLightOnlyDiffuse(vec3 posicion, vec3 intensidad);
SceneLight* setDireccionalLight(vec3 direccion, vec3 intensidad);
SceneLight* setSpotLight(vec3 posicion, vec3 direccion, vec3 intensidad, float factor);
```
En donde (para aquellas luces que aplican), ***posicion*** es la posición de la luz en el mundo, ***intensidad*** define en RGB el color de la luz (cada componente entre 0 y 1), ***direccion*** define un vector normalizado en cuyo sentido apunta la luz, y en el caso de la luz spot, ***factor*** define el radio del área de acción de la luz.

Por ejemplo, si quisieramos colocar una luz spot verde cálida que apunte desde arriba hacia el origen de la escena, podríamos agregarla de la siguiente forma:

`SceneLight* spotLight = lightingManager->setSpotLight(vec3(0f), vec3(0f, 0f, -1f), vec3(0f, 0.6f, 0f), 4f);`

El comando anterior, agregó la luz a la escena, pero también nos devuelve la luz por si queremos guardar una referencia a ella para utilizarla luego.

De ya contar con una instancia de una SceneLight, otra forma de agregar una luz con el LightingManager es la siguiente:

`void addLight(SceneLight* light)`

De esta forma agregará la luz que le pasemos como parámetro a la escena.

Si lo que se quiere es conocer todas las luces existentes en una escena, podemos utilizar el siguiente método de LightingManager:

`list<SceneLight*>* getLights()` 

### Borrando de luces de la escena
De la misma forma que para agregar, existe en el LightingManager métodos para borrar una luz. Este es:

`void removeLight(SceneLight* light);`

En donde le debemos pasar como parámetro el puntero a la luz que queremos eliminar de la escena (la luz que le pasemos no se borrará físicamente de la memoria, solo de la escena).

### Agregando luces a un objeto
Así como podemos agregar luces SceneLight a una escena, también podemos agregar luces a un objeto utilizando las ObjectLight. Estas no son mas que una adaptación de las SceneLights (extienden de estas) para poder ser utilizadas en objetos.
Para agregar una ObjectLight a un objeto se puede utilizar el siguiente método de la clase Object:

`void addLight(ObjectLight* light)` 

Mientras que para conocer las luces que contiene un objeto, se puede invocar al siguiente método de Object:

`vector<ObjectLight*>* getAttachedLights()`
