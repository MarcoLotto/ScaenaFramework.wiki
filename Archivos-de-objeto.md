Asi como existen los archivos de definición de escena para definir todos los aspectos de una escena desde un archivo, también existen los archivos de definición de objeto para definir las propiedades de un objeto. Luego este archivo de objeto puede ser referenciado o bien desde un tag Object de un archivo de definición de escena o bien desde código.

### Archivos de objecto desde el código
Así como podiamos instanciar una escena desde un archivo de escena en el código, también podemos hacerlo con un objeto utilizando el siguiente método de la clase Objectfactory:

`static Object* loadObjectFromFile(const char* filename);`

Este objeto recibe como parámetro la ruta del archivo de definición de objeto correspondiente y devuelve una instancia con el objeto final. Un ejemplo de esto puede ser:

`Object* object = ObjectFactory.loadObjectFromFile("Definitions/Objects/myObject.xml");`

Existe en ObjectFactory otras firmas sobrecargadas de loadObjectFromFile las cuales permiten pasarle una objeto ya instanciado para que en vez de crearlo, solo le complete los datos necesarios. Esto es muchas veces muy útil ya que una práctica muy común es extender de la clase Object para poder tener objectos con comportamiento particular según el caso.

### Archivos de objeto desde archivos escena
La otra forma de utilizar un archivo de objecto es como dijimos, utilizando el tag de ***Object*** desde un archivo de escena y pasandole en la propiedad ***path*** la ruta del archivo en cuestión (mas información en ***Archivos de escena***).

### Estructura de un archivo de objeto
Todo archivo de definición de objeto tiene un cuerpo como el siguiente:

<Object id="ship" class="Object" meshPath="Modelos/shipModel.smf">

</Object>

En donde el atributo ***id*** es obligatorio e identifica al objecto en el código, así como el ***meshPath*** que identifica al archivo de modelo o mesh a renderizar (mas sobre meshes en en apartado ***Mesh***).

Dentro de los tags de Object, debemos colocar uno o mas tags de ***Mesh***, que identificará las propiedades cada mesh dentro del archivo referenciado por mesh path.

<Mesh name="Body">
		<Material>
			<Ambient>0.4</Ambient>

			<Diffuse>0.6</Diffuse>

			<Specular>0.9</Specular>

			<Bright>0</Bright>
		</Material>

		<Texture>
			<UVTranslation>
				<X>0</X>

				<Y>0</Y>
			</UVTranslation>

			<UVScale>
				<X>1</X>

				<Y>1</Y>
			</UVScale>

			<UVRotation>
				<X>0</X>

				<Y>0</Y>
			</UVRotation>

			<DiffuseMap>
				<Map>./Textures/Difusas/door_mtl1_diffcol.png</Map>
			</DiffuseMap>
		</Texture>

		<Transformations>
			<Translation>
				<X>0</X>

				<Y>0</Y>

				<Z>-5</Z>
			</Translation>

			<Rotation>
				<X>0</X>

				<Y>0</Y>

				<Z>0</Z>
			</Rotation>

			<Scale>
				<X>0.03</X>

				<Y>0.03</Y>

				<Z>0.03</Z>
			</Scale>
		</Transformations>

