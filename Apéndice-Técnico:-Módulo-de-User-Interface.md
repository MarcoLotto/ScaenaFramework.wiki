Implementar una interfaz de usuario propia del framework permitirá adaptar el mismo a cualquier plataforma, logrando la independencia de cada plataforma en particular.
Este diseño de interfaces permite realizar animaciones y transiciones complejas entre componentes y forms (por ejemplo podemos hacer que un form desaparezca de la pantalla moviéndose hacia un costado de la misma mientras disminuye su tamaño y se transparenta gradualmente).

Un diagrama de clases de este esquema sería el siguiente:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/User%20Interface.png)

Lo anterior es posible gracias al UIState que representa un estado para un momento particular. Del mismo se desprenden UIPartialTextureState que permite tomar partes de una imagen, y UIDynamicTextureState que permite realizar animaciones de imágenes. Todo esto logra animarse interpolando estados a través del tiempo en UIStateHolder.

A su vez el UIStateHolder es utilizado por los UIElements del cual heredan todos los componentes del sistema (botones, checkbox, forms, etc).

Por último, UIController es el punto de control de Forms, en el cual se realiza la verificación de interacción del usuario con la pantalla, y se le otorga foco a cada componente.


