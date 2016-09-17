En orden de abstraer al framework de la plataforma utilizada, se necesita un punto de entrada en común y una clase que haga de mediador entre la plataforma y la aplicación. Esto se resuelve con la clase WindowConnector como se muestra a continuación:

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/WindowConnector.png)

Como se observa, WindowConnector define la firma para que el usuario del framework implemente qué sucederá cuando se deba hacer un update de la pantalla, un render, un movimiento del mouse o punto/s de touch, cambie el tamaño de la pantalla, etc.
Es decir, cada usuario del framework, deberá extender de WindowConnector, para implementar el punto de entrada de su aplicación. 

A su vez, cada plataforma que utilice el framework, deberá hacer uso de WindowConnector para llamar a cada método cuando lo considere conveniente. 
