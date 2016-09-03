Si bien una escena puede construirse instanciandola y agregando objetos y luces desde el código, Scaena proporciona un método mas directo para crear escenas. Este método se basa en la utilización de archivos en formato XML para definir tanto como esta compuesta una escena, como también todas las propiedades de cada objeto.

En el apartado de ***Escena*** se mencionó que una escena podía crearse con un único comando si se contaba con un archivo de definición de escena, este comando se encuentra en la clase SceneLoader y es:

`static Scene* loadFromXmlFile(const char* filename);`

Donde filename es la ruta al archivo de definición de escena. Un ejemplo de esto podría ser:

`Scene* scene = SceneLoader::loadFromXmlFile("Definitions/Scenes/scene.xml");`

Esto instanciará una escena nueva con todos los objetos y luces que indique este archivo (lo único a tener en cuenta es que debe asignarse una cámara activa a la escena, ver el apartado de ***Escena*** para mas información).

### Estructura de un archivo de escena
Los archivos de escena son aquellos que definen como esta compuesta una escena, es decir, que objetos compondrán a esta, su transformación en el mundo (posición, rotación y escala) y todas las luces con sus transformaciones y características.

Todo archivo de definición de escena tiene la siguiente estructura básica:
```
<Scene name="nombreDeMiEscena">

</Scene>
```

Luego dentro de este cuerpo, puede colocarse tantas definiciones de objetos y luces como se desee. Una definición de un objeto seria por ejemplo la siguiente:
```
<Object path="Definitions/Objects/sofa.xml">
	<Transformations>
		<Translation><X>2.1</X><Y>3.1</Y><Z>0.23</Z></Translation>
		<Rotation><X>0</X><Y>0</Y><Z>336.5</Z></Rotation>
		<Scale><X>0.9</X><Y>0.9</Y><Z>0.9</Z></Scale>
	</Transformations>
</Object>
```

Donde el path del tag de Object sería la ruta al archivo de "Definición de Objeto" correspondiente. El tag de transformaciones define las transformaciones que tendrá ese objeto objeto en la escena (su posición, rotación y escala).

Además de objetos puede agregarse luces, un ejemplo de estas sería:
```
<Light type="PointDiffuse">
	<Position><X>0.3</X><Y>2.5</Y><Z>2</Z></Position>
	<Intensity><X>0.6</X><Y>0.6</Y><Z>0.6</Z></Intensity>
</Light>
```

Esto por ejemplo define que en la posición (0.3, 2.5, 2) existirá una luz de color RGB(0.6, 0.6, 0.6) de tipo ***point diffuse***, lo cual está definido por el atributo ***type*** del tag ***Light*** (mas sobre tipos de luces en el apartado ***Iluminación***).

Un ejemplo mas completo de un archivo de escena podría ser:
```
<Scene name="nombreDeMiEscena">
    <Object path="Definitions/Objects/sofa.xml">
        <Transformations>
                <Translation><X>2.1</X><Y>3.1</Y><Z>0.23</Z></Translation>
                <Rotation><X>0</X><Y>0</Y><Z>336.5</Z></Rotation>
                <Scale><X>0.9</X><Y>0.9</Y><Z>0.9</Z></Scale>
        </Transformations>
    </Object>

    <Object path="Definitions/Objects/mesitaDeCafe.xml">
        <Transformations>
                <Translation><X>0</X><Y>1</Y><Z>0.3</Z></Translation>
                <Rotation><X>0</X><Y>0</Y><Z>0</Z></Rotation>
                <Scale><X>0.7</X><Y>0.7</Y><Z>0.7</Z></Scale>
        </Transformations>
    </Object>

    <Light type="PointDiffuse">
        <Position><X>0.3</X><Y>2.5</Y><Z>2</Z></Position>
        <Intensity><X>0.6</X><Y>0.6</Y><Z>0.6</Z></Intensity>
    </Light>

    <Light type="Spot">
        <Position><X>0.6</X><Y>-2.4</Y><Z>3</Z></Position>
        <Direction><X>0</X><Y>-0.3</Y><Z>-0.953939</Z></Direction>
        <Intensity><X>0.2</X><Y>0.21</Y><Z>0.2</Z></Intensity>
        <Factor>7</Factor>
    </Light>
</Scene>
```

En este archivo se agregan dos objetos a la escena, cada uno referenciando a su archivo de definición de objeto por el atributo ***path*** del tag Object, y dos luces, una de tipo puntual difusa y otra de tipo spot (la cual a diferencia de una puntual tiene una dirección y una amplitud o factor de apertura del foco de luz).
