Las texturas son otra de las partes esenciales del sistema. Ellas están tanto en 2D en la interfaz de usuario, como también actuando de mapas para modelos o bien siendo generadas y utilizadas por el pipeline de renderizado para formar complejos efectos visuales.

![](https://github.com/MarcoLotto/ScaenaFramework/blob/master/Documentation/WikiImages/Texture.png)

Utilizando la clase abstracta Texture, nos aseguramos que cualquier textura (generada a partir de archivo o generada por la GPU) pueda ser cargada en shader de la misma forma y verificar su validez.

* TextureManager: Se encarga de proveer al FileTexture de la información de la textura y proveer cache de texturas. Delega a su vez en TextureLoader para la carga física de la misma.
* TextureLoader: Es el encargado de cargar las texturas de filesystem. Delega a su vez en los TextureLoader particulares para cada tipo de textura.
* PngTextureLoader / OtherImpTextureLoder: Representan los parser de texturas para cada formato en particular. Podrían agregarse nuevos tipos.
* FileTexture: Representa a una textura cargada desde un archivo en disco u otra ubicación.
* MemoryTexture: Permite la carga de texturas por parte del API (o device), para luego ser escritas por un frame buffer. Inicia el concepto de Writelock y filtros configurables.
* ApiTexture: Permite la carga de texturas desde el API, indicando el tamaño y formato de la misma.
* DepthTexture: Permite la carga de texturas de Depth o profundidad desde el API.
