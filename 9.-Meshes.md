En una escena una de las cosas mas importantes es la geometría. La geometría está formada por unos puntos en el espacio denominados ***vertices*** que se relacionan entre si generando la misma. Esta geometría por lo general se le denomina Mesh (modelo) y esta es la nomenclatura que utiliza Scaena. 

Un Mesh puede ser creado de diversas maneras, desde la engorrosa tarea de definir vértice por vértice en el código, hasta el uso de herramientas de modelado como 3D Studio Max. 
De utilizarse este último método la geometría es exportada en ficheros de formato ***FBX*** (propietario de Autodesk) y luego es transformado a ***SMF*** (Scana Model File) que es el formato que soporta Scaena (mas sobre esto en el apartado de ***Scana Model Files***).

Dentro del código de Scaena tenemos una entidad denominada también Mesh. Un mesh puede estar (y usualmente lo está) compuesto por mas de un mesh. Se forma entonces, una jerarquia de meshes, en donde cada mesh puede tener un padre y múltiples hijos. Cada transformación que se le aplica a un mesh padre le afecta a los hijos pero no viceversa.

Podemos agregar mesh hijos a otro mesh utilizando el siguiente método de la clase Mesh:

`void addChild(Mesh* child)`

Y podemos consultar los mismos con:

`vector<Mesh*>* getChilds()`

Cada mesh posee un nombre o id, por lo que podemos operar con submeshes utilizando ese nombre:
* ***Encontrar un submesh:*** `Mesh* findSubMesh(string name)`
* ***Borrar un submesh:*** `bool deleteSubMesh(string name)`
* ***Swap de submesh por otro:*** `bool swapSubMesh(string nameToRemove, Mesh* meshToInsert)`


### Recursos de un mesh
Un mesh tiene internamente una serie de recursos que pueden utilizarse. Estos recursos sirven para asignarle transformaciones, materiales, texturas, información de geometría, etc. Todos estos recursos extienden de una clase denominada ***ChargeableResource*** que trata de optimizar la carga de cada uno de estos recursos en memoria de video para cada frame (que suele ser un cuello de botella).
A continuación se detallan cada uno de los recursos disponibles:

* ***Transformation:*** Guarda las transformaciones como posición, rotación y escala del mesh, optimizando para solo calcular matrices de transformación al efectuar cambios en estos o en meshes padres. Puede accederse de la siguiente manera:  `Transformation* getTransformation()`
* ***MeshMaterial:*** Guarda la información de materiales del Mesh (como color ambiente, difuso y especular). Estos factores determinarán como reaccionará la superficie del mesh al ser alcanzado por la luz. Se puede acceder a este recurso de la siguiente manera: `MeshMaterial* getMaterial()`
* ***DifuseMap:*** Guarda la información del mapa o textura difusa para el mesh. Esto quiere decir, por que textura estará recubierta la superficie del mesh. Puede accederse con: `DiffuseMap* getDiffuseMap()`
* ***NormalMap:*** El normal map es similar al mapa difuso, solo que en este caso no se aplica una textura directamente sobre el mesh, si no que se hace uso de una textura denominada ***mapa de normales***. Este mapa que puede generarse con muchos programas de diseño, intenta determinar donde hay zonas elevadas y detalles en la geometría y con esa información modificar las normales del mesh en esos puntos. De esta forma cuando la luz alcanza esas zonas tiene un comportamiento diferente a las demás por lo que parece que el mesh tiene mas detalles del que realmente tiene. Hacer esto mismo pero con geometría pura sería sumamente costoso y mucho mas trabajo para el diseñador de modelos. Puede utilizarse para esto: `NormalMap* getNormalMap()`
* ***DisplacementMap:*** Este tipo de mapa es similar al NormalMap pero en vez de modificar las normales en ciertos puntos, utiliza el punto de vista de la cámara para simular elevaciones en la geometría cuando realmente no están allí. Para eso se utiliza un mapa de alturas (en tonalidades de grises). Puede accederse con: `DisplacementMap* getDisplacementMap()`
* ***MeshBuffers:*** Este recurso contiene la información de geometría del mesh. Esto es, información de cada uno de los vértices, indices, normales, tangentes y binormales. Al cargase el mesh, se carga toda esta información también. Se puede acceder con: `MeshBuffers* getMeshBuffers()`
* ***UVTransformations:*** Este recurso define las transformaciones de los mapas en el mesh (DifuseMap, NormalMap y DisplacementMap). Es lo mismo que las transformaciones para un objeto 3D pero en 2D para las texturas. Puede accederse con: `UVTransformations* getUVTransformations()`

### Bouding box y colisiones
Cada mesh al generarse, genera también información para bounding box. Esto es una técnica para calcular colisiones entre objetos (u objetos contra planos o rectas) que se utiliza también en la implementación de técnicas de Viewing Frustum para las cámaras.

Para acceder al bounding box de un mesh puede utilizarse el método:
`BoundingBox* getBounding()`

Podemos comprobar si un mesh colisiona con otro utilizando:

`bool isColliding(Mesh* otherMesh)`

O también si el mesh actual colisiona con una recta (el segundo método guarda además todos los puntos de colisión):
```
bool isIntersecting(LineR3* line)
bool isIntersecting(LineR3* line, list<vec3>* lineIntersectionPoints)
```

### Clonado de Mesh
Los meshes también pueden ser clonados, lo cual clonará todos sus recursos en instancias separadas (igualmente la información de textura y geometría es única en toda la aplicación, lo que se clona son los objetos).
Esto se puede realizar con:

`virtual Mesh* clone()`
