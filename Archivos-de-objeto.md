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
```
<Mesh name="shipWings">
		<Material>
			<Ambient>0.4</Ambient>
			<Diffuse>0.6</Diffuse>
			<Specular>0.9</Specular>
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
				<Map>./Textures/Difusas/wings_texture.png</Map>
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
</Mesh>
```

Como se puede observar en el código anterior, cada tag de Mesh tiene su atributo ***name***, este atributo debe coincidir con el nombre del mesh particular (al crear un modelo en un programa de modelado como 3D Studio Max, a cada modelo se le asigna un nombre). A continuación seguiremos examinando cada parte del código anterior de Mesh.

### Tag de Material del Mesh
En el ejemplo anterior, se puede ver que dentro del tag de Mesh, existe un tag de Material, esto define como se comportará el mesh ante la luz. 
El factor de ***Ambient*** define la intensidad que tendrá los colores del mesh incluso cuando no se le aplique luz directamente. Valores cercanos a cero, hará que al no aplicarle luz directamente sobre el objeto, este se vea negro, mientras que valores cercanos a 1 hará que los colores se vean muy saturados.
El factor ***Diffuse*** definirá como variará la intensidad del color del mesh al aplicarle luz directamente sobre el. Un factor cercano a 1 hará que al aplicarle luz sobre el objeto, los colores de este se saturen, mientras que valores cercanos a creo, hará que no le afecte el aplicarle luz sobre el mismo.   
El factor ***Specular*** definirá si el material tiene reacciones a la luz mas cercanas a una superficie muy pulida como un metal al aplicarle valores cercanos a 1 de specular, mientras que con valores mas cercanos a cero, los colores del mesh se comportarán como un material rugoso, como la madera al aplicarle luz sobre este.

### Tag de Texture del Mesh


