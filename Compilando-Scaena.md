### Pre requisitos
OpenGl 4.2 o superior debe estar instalado en la maquina cliente antes de ejecutar la aplicación en Windows y/o Linux. Asegúrese que posee los últimos drivers de vídeo instalados.
En Android e IOS el dispositivo debe ser compatible con OpenGLES2 o OpenGLES 3 (casi la totalidad de los dispositivos del mercado soportan estas características). En el caso de Android, la versión del SO debe ser mayor o igual a 4.1.

### Compilando para Ubuntu (u otras distribuciones)
Primero, se necesitan las librerias de GL:
```
sudo apt-get install freeglut3 freeglut3-dev
sudo apt-get install libglew-dev
```
Ahora, vaya a la carpeta principal del proyecto (donde se encuentra el archivo Makefile) y ejecute:
```
make
```
Esto compilará todos los módulos (WindowConnector, Graphics y el proyecto de ejemplo, ExampleProject). Esto no compilará ModelTransformer porque no siempre es necesario y se necesita las librerías de fbx para realizar esto.

Si lo que se desea es compilar un proyecto particular, ir entonces a la carpeta de ese proyecto y ejecutar:
```
make -f [projectName].makefile
``` 
### Compilando para Windows
Se debe contar con Visual Studio 2012 o superior instalado para compilar el proyecto. Luego, para compilar la librería Graphics, simplemente se debe abrir el archivo Graphics.sln localizado en la carpeta del proyecto Graphics y compilarlo desde Visual Studio.

Si lo que se quiere es compilar un proyecto entero (como por ejemplo ExampleProject), ir a la carpeta de ese proyecto, abrir por ejemplo ExampleProject.sln y compilarlo desde Visual Studio (todas sus dependencias incluida Graphics se compilarán automáticamente). Esto mismo aplica para el proyecto ModelTransformer.
 
### Compilando para Android
La aplicación para Android puede compilarse tanto desde Linux como desde Windows, pero debe contarse con el programa GNU Make instalado. 
Además, debe contarse con Android SDK y NDK en su máquina. Estos dos pueden ser descargados oficialmente desde aquí:
* ***SDK (Android Studio no es requerido, solo el SDK):*** https://developer.android.com/studio/index.html
* ***NDK:*** https://developer.android.com/ndk/downloads/index.html

Una vez descargado, ir a la carpeta del SDK y ejecutar el archivo ***SDK Manager***. Al ejecutarlo, le permitirá actualizar las versiones de Android del SDK. Instale todo el contenido del paquete ***Android 4.0.3 (API 15)*** (la versión es muy importante).

Luego ir a la carpeta de ***su proyecto*** (por ej. ExampleProject) donde se encuentra el archivo android-build.makefile. Para generar el apk ejecutar lo siguiente (por defecto con api-key debug):
```
make -f android-build.makefile ANDROID_SDK_DIR=[path to sdk/tools] ANDROID_NDK_DIR=[path to ndk folder]
```
por ejemplo:
```
make -f android-build.makefile ANDROID_SDK_DIR=C:/Users/Marco/Documents/android-sdk/tools ANDROID_NDK_DIR=C:/Users/Marco/Documents/android-ndk-r10
```
Esto generará el ***.apk*** y lo instalará en su dispositivo si el mismo está conectado.

### Compilando para IOS
Para compilar una aplicación IOS, se necesita clonar este repositorio en un sistema operativo Mac. Luego se debe ir a la carpeta de su proyecto (por ejemplo ***ExampleProject*** o ***ClothDemo***). Allí encontrará un archivo llamado IOS_Project.xcodeproj que es un archivo de proyecto de Xcode.
Se debe abrir ese archivo con Xcode y compilarlo. Notar que para ejecutar la aplicación en un dispositivo físico se necesitará de un certificado de desarrollador de Apple (los cuales son pagos), pero en el caso de no poseer uno, igualmente puede ejecutarse en un emulador (Xcode provee emuladores para varios dispositivos).

