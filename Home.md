Scaena es un framework destinado a realizar aplicaciones multiplataforma con fuerte contenido gráfico (actualmente soportando Windows, Linux, Android 4.1 en adelante e IOS), pero pudiendo extenderse a casi cualquier plataforma que soporte C++ como lenguaje nativo.

¿A que me refiero con fuerte contenido gráfico? Es decir aplicaciones cuyo principal objetivo sea renderizar en pantalla contenido en 3D / 2D. Podría ser por ejemplo una aplicación para diseño de viviendas para arquitectura, un simulador de vuelo, juegos, etc.

Si es la primera vez que accede a esta wiki recomendamos utilizar el siguiente orden para los temas y basarse en el proyecto ***ExampleProject*** que se encuentra en este repositorio.

### Documentación de uso del framework (Guía de usuario)
A continuación se lista el orden recomendado para la documentación de uso del framework. Recordar que en el repositorio se encuentra el proyecto ***ExampleProject*** en el cual se ejemplifica todo lo mencionado aquí:

* [Compilando un proyecto de Scaena](https://github.com/MarcoLotto/ScaenaFramework/wiki/Compilando-Scaena)
* [Construcción de un proyecto básico con Scaena](https://github.com/MarcoLotto/ScaenaFramework/wiki/Construcci%C3%B3n-de-un-proyecto-b%C3%A1sico-con-Scaena)
* [Escenas](https://github.com/MarcoLotto/ScaenaFramework/wiki/Escenas)
* [Archivos de escena](https://github.com/MarcoLotto/ScaenaFramework/wiki/Archivos-de-escena)
* [Archivos de objeto](https://github.com/MarcoLotto/ScaenaFramework/wiki/Archivos-de-objeto)
* [Iluminación](https://github.com/MarcoLotto/ScaenaFramework/wiki/Iluminaci%C3%B3n)
* [Objetos](https://github.com/MarcoLotto/ScaenaFramework/wiki/Objetos)
* [Meshes](https://github.com/MarcoLotto/ScaenaFramework/wiki/Meshes)
* [Scaena Model Files (SMF)](https://github.com/MarcoLotto/ScaenaFramework/wiki/Scaena-Model-Files-(SMF))
* [Cámaras](https://github.com/MarcoLotto/ScaenaFramework/wiki/C%C3%A1maras)
* [Render Pipeline](https://github.com/MarcoLotto/ScaenaFramework/wiki/Render-Pipeline)
* [Render Stages](https://github.com/MarcoLotto/ScaenaFramework/wiki/Render-Stages)
* [Input & Output del dispositivo](https://github.com/MarcoLotto/ScaenaFramework/wiki/Input-&-Output-del-dispositivo)

### Documentación de Arquitectura
Si se desea un desarrollo y entendimiento mayor del framework, se cuenta con la documentación de arquitectura, la cual contiene descripciones, diagramas de clase/secuencia y decisiones de diseño para los módulos más importantes del sistema. A continuación se detallan los mismos:
* [Esquema general simplificado](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-Esquema-general-simplificado)
* [Módulo de API gráfica](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-API-gr%C3%A1fica)
* [Módulo de texturas](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-texturas)
* [Módulo de Modelos](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-modelos)
* [Módulo de Render Pipeline](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-Render-Pipeline)
* [Frame Buffer Manager](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-Frame-Buffer-Manager)
* [Módulo de escena, objetos e iluminación](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-escena,-objetos-e-iluminaci%C3%B3n)
* [Módulo de Shaders](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-Shaders)
* [Módulo de User Interface](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-M%C3%B3dulo-de-User-Interface)
* [Compatibilidad con plataformas (IOS / Android / PC)](https://github.com/MarcoLotto/ScaenaFramework/wiki/Arquitectura:-Compatibilidad-con-plataformas-(IOS---Android---PC))

### Test sessions
Para la ejecución de tests unitarios y de integración se utilizará un proyecto denominado ***Test*** dentro del directorio ***Graphics/Test***. Para correr los mismos se debe entrar al archivo de solución de Visual Studio ***Test.sln***, compilarlo y ejecutarlo. Esto correrá todos los tests e informará por consola el resultado.

Además el framework se probó en los siguientes dispositivos, siendo todos compatibles:
* PC, Windows 7, 8, 10
* PC, Ubuntu 14
* Moto G (Primera Generación), Android 4.3
* Moto G (Primera Generación), Android 5.1
* Moto G (Tercera Generación), Android 6.0
* Samsung S6, Android 6.0
* LG L70, Android 4.1
* Ipod Touch (Quinta Generación)
* Emuladores de Iphone 6, Iphone 6 plus y Iphone 5

En ningún dispositivo probado se encontraron incompatibilidades. Recordar igual que la versión mínima para Android es la 4.1.
 