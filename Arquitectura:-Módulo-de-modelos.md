Los modelos o ***Mesh*** son una parte central del sistema. Ellos representan el componente físico de todo objeto 3D del framework. 
Los mesh físicamente están compuestos de vértices interconectados, es decir, posiciones en el espacio 3D que forman una figura. Esta información de vértices y sus interconexiones, así como también su información de normales y tangentes, se cargará dentro del sistema en un ***MeshBuffer***. Este componente se encargará de la carga y replicado de geometría.

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/Mesh.png)

A un mesh se le debe poder definir cosas como un material (es decir cómo reaccionará ante la luz), un diffuse map o textura difusa, que no es más que una textura que recubre al mesh, su transformación, las transformaciones de sus texturas (UvTransformation), mapa de normales o un mapa de distorsión, entre otros. Cada uno de estos recursos es opcional en un Mesh, pero el usuario final debe decidir cual usar en cada momento.
Todo esto es posible definirlo, gracias a una interfaz (clase abstracta por ser C++) llamada ***ChargeableResource*** que obliga a implementar a cada recurso como se cargará en un Shader y como se clonará.
