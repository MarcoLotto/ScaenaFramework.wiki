En orden de plantear un sistema de creación de escenas 3D que sea fácil y ordenado para el usuario, el sistema tendrá la siguiente estructura:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/LightsSceneAndObjects.png)

El sistema se compondrá de Scenes o escenas las cuales definen todo el contenido que se mostrará en pantalla. Las Scenes son cargadas en un Stage de geometría del Render Pipeline. Luego el pipeline se encargará de su renderizado dependiendo de que stages tenga configurados.
Lo relevante aquí es la creación de contenido para una escena. Básicamente, un Scene consta de tres componentes, una cámara que será el punto de vista, un ObjectManager que es el lugar donde se cargarán todos los objetos (Objects) que se mostrará en la escena y un LightingManager que es el lugar en donde se cargarán todas las luces propias de la escena (SceneLights).

Además de esto, los objetos pueden también tener luces (ObjectLights) y la diferencia con las SceneLights es que la primera mantendrá una posición, rotación y escala siempre relativa con el objeto (es decir se mueve con el objeto), mientras que la segunda mantiene una transformación absoluta en la escena.
Las luces cargadas en el LightingManager pueden además tener información de sombreado. Para esto el LightingManager hace uso de un ShadowManager el cual se encarga de recolectar la información de sombreado de la escena y depositarla en los ShadowData. Luego en la etapa de iluminación del pipeline, se hará uso de esta información.

A continuación se muestra en detalle la estructura de un Object, su creación y la creación de Scenes a partir de archivos:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/LightsSceneAndObjects2.png)

Se observa que un Object está compuesto por un Mesh (que a su vez puede estar compuesto por una jerarquía de meshes si se desea). Además, contará con un ObjectTransformation para guardar y calcular (sólo cuando sea necesario) su posición, rotación y escala (la diferencia entre ObjectTransformation y Transformation es que el primero también calcula las transformaciones de las luces del objecto).

Existirá además, un Factory para Objects y otro para Scenes. Estas entre otras opciones, tendrán la posibilidad de cargar cada uno de ellos mediante un archivo de escena o de objeto.
El archivo de escena determina todos los objetos y luces que habrá en la escena, mientras que un archivo de objeto determina las características propias del objeto como materiales, transformaciones relativas al objeto, texturas, luces del objeto, etc.
