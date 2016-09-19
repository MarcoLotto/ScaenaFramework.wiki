Una cámara es el punto de vista de la escena. Depende de donde esté la cámara, su dirección y transformaciones, es como veremos el mundo. 
Cada escena cuenta con una cámara principal, la cual se le debe asignar. Una cámara puede ser transformada (cambiada de posición, rotada, modificar su punto de vista, etc). 

Hay dos tipos de cámaras, primera y tercera persona. Estas clases son:
* CamaraPrimeraPersona
* CamaraTerceraPersona
Estas dos clases extienden de otra clase genérica: ***Camara***.

La diferencia entre una cámara primera o tercera persona es que la primera no es un punto fijo el que determina la posición de la cámara, si no la cámara misma (tiene una dirección, no un punto de visión). La segunda en cambio, tiene un punto fijo determinado el cual, cuando este su mueve, también lo hace la cámara.

### Propiedades de las cámaras 
A toda cámara, además de crearla y configurarla, debe también invocarse su método update en cada ciclo. 
Una cámara (cualquiera de las dos), permite setear los siguientes aspectos:

* ***setUpDireccion(vec3 direccion)***: Define cual es la dirección "hacia arriba" de la cámara
* ***setRotationPitch(float angle)***: Define la rotación en sentido ***pitch***
* ***setRotationRoll(float angle)***: Define la rotación en sentido ***roll***
* ***setRotationYaw(float angle)***: Define la rotación en sentido ***yaw***
* ***setPerspective(float angle, float ratio, float nearD, float farD)***: Define la perspectiva de la cámara

Además en el caso de la cámara ***primera persona*** se permite definir:
* ***moveFront(float velocity)***: Mover hacia adelante con una determinada velocidad (positiva o negativa)
* ***moveSide(float velocity)***: Mover hacia un lado con una determinada velocidad (positiva o negativa)
* ***moveUp(float velocity)***: Mover hacia arriba con una velocidad (positiva o negativa)
* ***setEyePosition(vec3 position)***: Define la posición absoluta de la cámara en la escena

En el caso de la cámara en ***tercera persona*** se puede definir:
* ***setDistanceToPoint(float distance)***: Distancia al punto al cual mirará la cámara
* ***setLookAtPoint(vec3 lookAt)***: Posición del punto en la escena al cual mirará la cámara
* ***rotateEyePoint(vec3 rotation)***: Rota el ojo, sin tener en cuenta las restricciones de ángulo de la cámara

### Viewing Frustum
Toda cámara por defecto tiene la opción de realizar la técnica de viewing frustum. Esta técnica consiste en solo dibujar aquellos Meshes que son visibles por la cámara, ignorando los que no están en el rango de visión de la misma. La ventaja de esta técnica es puramente de performance, ya que uno de los mayores cuellos de botella en el renderizado gráfico es la comunicación entre la CPU y la GPU, por lo que enviar a dibujar menos implica un gran impacto de performance.


