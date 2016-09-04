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
```
<Object id="ship" class="Object" meshPath="Modelos/shipModel.smf">

</Object>
```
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
* El factor de ***Ambient*** define la intensidad que tendrá los colores del mesh incluso cuando no se le aplique luz directamente. Valores cercanos a cero, hará que al no aplicarle luz directamente sobre el objeto, este se vea negro, mientras que valores cercanos a 1 hará que los colores se vean muy saturados.
* El factor ***Diffuse*** definirá como variará la intensidad del color del mesh al aplicarle luz directamente sobre el. Un factor cercano a 1 hará que al aplicarle luz sobre el objeto, los colores de este se saturen, mientras que valores cercanos a creo, hará que no le afecte el aplicarle luz sobre el mismo.   
* El factor ***Specular*** definirá si el material tiene reacciones a la luz mas cercanas a una superficie muy pulida como un metal al aplicarle valores cercanos a 1 de specular, mientras que con valores mas cercanos a cero, los colores del mesh se comportarán como un material rugoso, como la madera al aplicarle luz sobre este.

### Tag de Texture del Mesh
El tag de ***Texture*** indica que mapas se agregarán al mesh. Un mapa o textura es básicamente una imagen (Scaena soporta actualmente solo imágenes en formato ***png***) el cual se aplica a la superficie del mesh en cuestión. La propiedades de este tag son las siguientes:
* ***UVTranslation:*** Indica el desplazamiento de la textura en los ejes X-Y. Al mover los valores de uvTranslation la textura cambiará de posición en el mesh.
* ***UVScale:*** Indica la escala de la textura. Escalas mas pequeñas harán que esta se replique multiples veces en el material como si de un patrón se tratase. Escalas mas grandes, amplificarán la textura a costa de una posible perdida de resolución en la misma.
* ***UVRotation:*** Rota la textura aplicada en el mesh. 
* ***DiffuseMap:*** Identifica la textura difusa que se aplicará sobre el mesh. Tiene como subtag el tag ***Map*** el cual indica el path o ruta a la textura en cuestión. La misma debe ser en formato ***png***.  
* ***NormalMap:*** (Opcional) Identifica la textura de normales que se aplicará sobre el mesh. La textura de normales se  utiliza para modificar las normales del mesh mediante una textura y simular así que el mismo tiene mas detalle del que realmente tiene. Tiene como subtags el tag ***Map*** el cual indica la ruta a la textura de normales en cuestión (en formato ***png***) y el tag ***Factor*** el cual indica que tanto se modificarán las normales del mesh, utilizando valores entre 0 y 1 .
* ***ParallaxMap:*** (Opcional) Identifica la textura POM (Parallax Occlussion Mapping) que se utilizará. Esta textura cumple la función de simular diferentes altitudes y detalles en la superficie del mesh que realmente no están ahí, si no que solo es una textura. Tiene como subtag el tag ***Map*** el cual indica el path o ruta a la textura (en png) y el ***Factor*** que indica que tanto se aplicará el factor de POM (entre 0 y 1).

### Tag de Transformations
Este tag identifica las transformaciones locales que se le aplica a este mesh. Es decir, si bien se le puede aplicar transformaciones al objeto en general externamente desde una escena, o aplicarle transformaciones a cada mesh desde un ***smf*** (ver mas en Scaena Model File), también se puede aplicar translaciones, rotaciones y escalas a cada mesh particular desde aquí.

### Tags de Mesh anidados
Al crear los modelos o mesh en programas de modelado como 3D Studio Max, es posible definir jerarquias de mesh, es decir que un mesh sea hijo de otro mesh padre. Esto ocasionará que las transformaciones aplicadas al mesh padre también afectarán a las del hijo, pero no de manera inversa. En estos casos, la forma de definir los mesh es diferente. Debe respetarse las jerarquías de los mesh, y en el caso de tener padres e hijos debe realizarse algo como lo siguiente:
```
<Mesh name="meshPadre">
        <Material> ... </Material>
        <Texture> ... </Texture>
        <Transformations> ... </Transformations>

        <Mesh name="meshHijo1">
	      <Material> ... </Material>
	      <Texture> ... </Texture>
	      <Transformations> ... </Transformations>
        </Mesh>
</Mesh>
```

### Luces en objetos
Un objeto puede contener también luces así como las puede contener una escena. La diferencia básica entre las luces de un objeto y de una escena, es que las primeras responden a las transformaciones del objeto, es decir, cual se le aplica una transformación externa al objeto, esta también se aplica a las luces. 
Imaginemos por ejemplo a un objeto Auto, el cual tiene dos luces, una para cada faro delantero. En este caso, nosotros queremos que al mover el auto, las luces también se muevan con este, por lo que poner estas luces en la escena no es una buena opción. La solución será agregarselas al objeto. La forma de hacer esto mediante los archivos de definición de objetos es la siguiente:
```
<Light type="Point">
	<Position>
		<X>-1.5</X>
		<Y>4.4</Y>
		<Z>-1.7</Z>
	</Position>

	<Intensity>
		<X>0.4</X>
		<Y>1.6</Y>
		<Z>1.6</Z>
	</Intensity>
</Light>
```
Como se puede ver, es la misma definición que una luz para una escena, solo que en vez de colocarlo en el archivo de definición de escena, se coloca en el de objeto. Los tipos de luces aplicables son los mismos que para las escenas (***Point***, ***Spot***, ***Directional***, ***PointDiffuse***).

### Ejemplo básico de un archivo de definición de objeto
Un ejemplo básico (pero completo) de un archivo de definición de objeto podría ser el siguiente:
```
<Object id="ship" class="Object" meshPath="Modelos/shipModel.smf">
    <Mesh name="shipWings">
        <Material>
                <Ambient>0.4</Ambient>
                <Diffuse>0.6</Diffuse>
                <Specular>0.9</Specular>
        </Material>

        <Texture>
                <UVTranslation> <X>0</X> <Y>0</Y> </UVTranslation>
                <UVScale> <X>1</X> <Y>1</Y> </UVScale>
                <UVRotation> <X>0</X> <Y>0</Y> </UVRotation>
                <DiffuseMap> <Map>./Textures/Difusas/wings_texture.png</Map> </DiffuseMap>
        </Texture>

        <Transformations>
                <Translation> <X>0</X> <Y>0</Y> <Z>-5</Z> </Translation>
                <Rotation> <X>0</X> <Y>0</Y> <Z>0</Z> </Rotation>
                <Scale> <X>0.03</X> <Y>0.03</Y> <Z>0.03</Z> </Scale>
        </Transformations>
    </Mesh>
  
    <Mesh name="shipCabin">
       <Material>
                <Ambient>0.3</Ambient>
                <Diffuse>0.5</Diffuse>
                <Specular>0.5</Specular>
       </Material>

       <Texture>
                <UVTranslation> <X>0</X> <Y>0</Y> </UVTranslation>
                <UVScale> <X>1</X> <Y>1</Y> </UVScale>
                <UVRotation> <X>0</X> <Y>0</Y> </UVRotation>
                <DiffuseMap> <Map>./Textures/Difusas/cabin_texture.png</Map> </DiffuseMap>
        </Texture>

        <Transformations>
                <Translation> <X>0</X> <Y>0</Y> <Z>-5</Z> </Translation>
                <Rotation> <X>0</X> <Y>0</Y> <Z>90</Z> </Rotation>
                <Scale> <X>0.1</X> <Y>0.1</Y> <Z>0.15</Z> </Scale>
        </Transformations>
    </Mesh>

    <Light type="Point">
        <Position>
                <X>-1.5</X>
                <Y>4.4</Y>
                <Z>-1.7</Z>
        </Position>

        <Intensity>
                <X>0.4</X>
                <Y>1.6</Y>
                <Z>1.6</Z>
        </Intensity>
    </Light>

    <Light type="Spot">
        <Position> <X>-2.3</X> <Y>7.2</Y> <Z>-3</Z> </Position>
        <Direction> <X>-0.432658</X> <Y>0.874949</Y> <Z>-0.217419</Z> </Direction>
        <Intensity> <X>2</X> <Y>0.4</Y> <Z>0.4</Z> </Intensity>
        <Factor>4</Factor>
    </Light>
</Object>
```