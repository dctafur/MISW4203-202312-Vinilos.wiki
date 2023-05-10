### Técnicas para la reducción de consumo y para evitar “Application Not Responding Errors” (ANRs)

#### Corrutinas

Las corrutinas son una herramienta de Android que brinda concurrencia y simplifica considerablemente la ejecución asíncrona del código. Estas ayudan a realizar operaciones de larga duración sin interrumpir la ejecución del hilo principal dedicado a la aplicación y sobre todo, a su interfaz gráfica de usuario. En el desarrollo del proyecto se implementaron corrutinas en los elementos de tipo _ViewModel_ para realizar operaciones como la consulta de información relacionada a la vista.

A continuación se muestra un ejemplo del uso de corrutinas en el proyecto:

```
class AlbumsViewModel : ViewModel() {
    ...

    private fun getAlbums() {
        viewModelScope.launch {
            _status.value = AlbumsStatus.LOADING
            try {
                _albums.value = _albumsRepository.getAlbums()
                _status.value = AlbumsStatus.DONE
            } catch (e: Exception) {
                _albums.value = listOf()
                _status.value = AlbumsStatus.ERROR
            }
        }
    }
}
``` 

#### Caching

En el entorno móvil de Android existen limitaciones a causa de los recursos computacionales, entre los cuales cabe resaltar la memoria. Es importante que al momento de elegir la representación de los datos, se optimice la creación de objetos, y se busquen tipos de datos más adecuados en cuanto a tamaño ocupado en la memoria.

Adicionalmente, se puede tolerar la complejidad extra en el acceso a los datos, ya que en cualquier caso, esta es considerablemente menor al impacto de realizar las peticiones por medio de la red para obtener la información. Por lo que en el desarrollo del proyecto se implementó una clase basada en el patrón _singleton_ para implementar un caché en Android, tal como se muestra a continuación:

```
class AlbumsCacheManager {

    companion object {

        @Volatile
        private var instance: AlbumsCacheManager? = null

        fun getInstance() =
            instance ?: synchronized(this) {
                instance ?: AlbumsCacheManager().also { instance = it }
            }
    }

    private var albums: ArrayList<Album>? = null

    fun addAlbum(item: Album) {
        if (albums == null) albums = ArrayList()
        albums!!.add(item)
    }

    fun addAlbums(items: List<Album>) {
        if (albums == null) albums = ArrayList()
        albums!!.addAll(items)
    }

    fun getAlbums(): List<Album>? {
        return albums
    }
}
```

De esta forma cuando se abra la vista de lista de álbumes, se tendrá en cuenta la información almacenada localmente en la memoria volátil, y se forzará que la primera vez se obtenga la información desde la red, y de ahí en adelante, se obtenga de la estructura en memoria RAM:

```
class AlbumsRepository {

    suspend fun getAlbums(): List<Album> {
        val albums = AlbumsCacheManager.getInstance().getAlbums()
        if (albums.isNullOrEmpty()) {
            val items = AlbumsApi.retrofitService.getAlbums()
            AlbumsCacheManager.getInstance().addAlbums(items)
            return items
        }
        return albums
    }
}
```

#### Caching de imágenes

Cuando se trabaja con imágenes es necesario administrar cada imagen como un archivo dentro del sistema Android, de forma que estos puedan estar disponibles para la aplicación y ser procesados como elementos gráficos. Dado que se busca optimizar el espacio de almacenamiento, es importante tener en cuenta la compresión de los archivos y el espacio de disco que se va a alojar. Es por ello que en el desarrollo de este proyecto se utilizó la librería Coil para tal fin.

Esta librería fue desarrollada para Kotlin y funciona con base en sus corrutinas. Se destaca por su velocidad, lograda por medio de optimizaciones en memoria y disco, reutilización de datos, entre otros; y también por su facilidad de uso. Esta se basa en OkHttp y Okio, y no aporta un tamaño considerable de código al empaquetado de la aplicación. A continuación se muestra el uso de la librería dentro de la aplicación:

```
class AlbumsListAdapter(
    private val dataset: List<Album>
) : RecyclerView.Adapter<AlbumsListAdapter.AlbumViewHolder>() {

    ...

    override fun onBindViewHolder(holder: AlbumViewHolder, position: Int) {
        val item = dataset[position]

        item.cover.let {
            val imgUri = item.cover.toUri().buildUpon().scheme("https").build()
            holder.coverView.load(imgUri) {
                placeholder(R.drawable.loading_animation)
                error(R.drawable.ic_broken_image_black_24dp)
            }
        }
    }
}
```

