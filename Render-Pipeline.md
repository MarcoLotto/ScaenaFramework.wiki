El render pipeline se podría decir que es el corazón de Scaena. Este es el que arma la secuencia de pasos desde que la geometría se envía a renderizar hasta que la imagen final se muestra en pantalla.
Para clarificar esto vamos a ver un ejemplo. 

Supongamos que la escena representa una habitación y que nosotros estamos viendo a través de los ojos de una persona que utiliza anteojos. Con los anteojos puestos, podemos ver la escena en su totalidad con normalidad, pero al quitarnos los mismos, comenzamos a ver toda la habitación borrosa.
Si nuestro problema es para ver de lejos, entonces veremos borroso a medida que los objetos se alejan de nuestro punto de visión, pero los veremos con normalidad a los que están cerca.
Si la habitación estuviese a oscuras y luego nos encienden luces muy brillantes, podríamos además estar cegados por la luz.

Si bien este ejemplo parece muy extraño, representa muchas de las situaciones en donde se puede aplicar distintos render pipelines. Un pipeline se compone de ***Render Stages***. Cada render stage aplica un nuevo filtro a la imagen o geometría.
Existen por ejemplo, render pipelines de blur (efecto borroso sobre una imagen), bloom (sensibilidad a la luz), depth of field (blur afectado por la distancia focal a los objetos), SSAO (Screen Space Ambient Occlussion), User Interface (despliega la interfaz de usuario sobre una imagen), iluminación (cuando se utiliza técnicas de Deferred Shading), etc.

// TODO