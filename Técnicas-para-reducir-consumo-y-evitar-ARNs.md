### Técnicas para la reducción de consumo y para evitar “Application Not Responding Errors” (ANRs)

#### Corrutinas

Las corrutinas son una herramienta de Android que brinda concurrencia y simplifica considerablemente la ejecución asíncrona del código. Estas ayudan a realizar operaciones de larga duración sin interrumpir la ejecución del hilo principal dedicado a la aplicación y sobre todo, a su interfaz gráfica de usuario. En el desarrollo del proyecto se implementaron corrutinas en los elementos de tipo _ViewModel_ para realizar operaciones como la consulta de información relacionada a la vista.

A continuación se muestran algunos ejemplos del uso de corrutinas en el proyecto:

```
class CollectorsListViewModel : ViewModel() {
    ...

    private fun getCollectors() {
        viewModelScope.launch {
            _status.value = CollectorsListStatus.LOADING
            try {
                _collectors.value = _collectorsRepository.getCollectors()
                _status.value = CollectorsListStatus.DONE
            } catch (e: Exception) {
                _collectors.value = listOf()
                _status.value = CollectorsListStatus.ERROR
            }
        }
    }
}
```

```
class AlbumsCreateViewModel : ViewModel() {
    ...

    fun createAlbum(album: Album) {
        viewModelScope.launch {
            _status.value = AlbumsCreateStatus.LOADING
            try {
                _albumsRepository.createAlbum(album)
                _status.value = AlbumsCreateStatus.DONE
            } catch (e: Exception) {
                _status.value = AlbumsCreateStatus.ERROR
            }
        }
    }
}
```

#### Caching

En el entorno móvil de Android existen limitaciones a causa de los recursos computacionales, entre los cuales cabe resaltar la memoria. Es importante que al momento de elegir la representación de los datos, se optimice la creación de objetos, y se busquen tipos de datos más adecuados en cuanto a tamaño ocupado en la memoria.

Adicionalmente, se puede tolerar la complejidad extra en el acceso a los datos, ya que en cualquier caso, esta es considerablemente menor al impacto de realizar las peticiones por medio de la red para obtener la información. Por lo que en el desarrollo del proyecto se implementó una clase basada en el patrón _singleton_ para implementar un caché en Android, tal como se muestra en el ejemplo a continuación:

```
class CollectorsCacheManager {

    companion object {

        @Volatile
        private var instance: CollectorsCacheManager? = null

        fun getInstance() =
            instance ?: synchronized(this) {
                instance ?: CollectorsCacheManager().also { instance = it }
            }
    }

    private var _collectors: ArrayList<Collector>? = null
    private val _albums: HashMap<Int, List<Album>> = hashMapOf()

    fun addCollector(item: Collector) {
        if (_collectors == null) _collectors = ArrayList()
        _collectors!!.add(item)
    }

    fun addCollectors(items: List<Collector>) {
        if (_collectors == null) _collectors = ArrayList()
        _collectors!!.addAll(items)
    }

    fun getCollectors(): List<Collector>? {
        return _collectors
    }

    fun addCollectorAlbums(collectorId: Int, items: List<Album>) {
        _albums[collectorId] = items
    }

    fun getCollectorAlbums(collectorId: Int): List<Album>? {
        return if (_albums.containsKey(collectorId)) _albums[collectorId] else listOf()
    }
}
```

De esta forma cuando se abra la vista de lista de coleccionistas, se tendrá en cuenta la información almacenada localmente en la memoria volátil, y se forzará que la primera vez se obtenga la información desde la red, y de ahí en adelante, se obtenga de la estructura en memoria RAM:

```
class CollectorsRepository {
    ...

    suspend fun getCollectors(): List<Collector> {
        val collectors = CollectorsCacheManager.getInstance().getCollectors()
        if (collectors.isNullOrEmpty()) {
            val items = CollectorsApi.retrofitService.getCollectors()
            CollectorsCacheManager.getInstance().addCollectors(items)
            return items
        }
        return collectors
    }
    
    ...
}
```

También, en el caché se definió una estructura de datos del tipo _HashMap_ que almacena la información de los álbumes de cada coleccionista, de forma que, una vez se hayan consultado los álbumes de uno de ellos, estos se almacenen para evitar una consulta de red la próxima vez que se requieran:

```
class CollectorsRepository {
    ...

    suspend fun getCollectorAlbums(id: Int): List<Album> {
        val collectorAlbums = CollectorsCacheManager.getInstance().getCollectorAlbums(id)
        if (collectorAlbums.isNullOrEmpty()) {
            val elements = CollectorsApi.retrofitService.getCollectorAlbums(id)
            val items = elements.map { item -> item.album }
            CollectorsCacheManager.getInstance().addCollectorAlbums(id, items)
            return items
        }
        return collectorAlbums
    }

    ...
}
```

Adicionalmente, haciendo uso de las mismas estructuras de datos de la lista de coleccionistas y los álbumes de cada coleccionista, se aprovecha el caché para obtener la información detallada de un coleccionista sin necisidad de realizar una consulta de red:

```
class CollectorsRepository {
    ...

    suspend fun getCollector(id: Int): Collector {
        val collectors = CollectorsCacheManager.getInstance().getCollectors()
        if (collectors.isNullOrEmpty())
            return CollectorsApi.retrofitService.getCollector(id)
        return collectors.find { item: Collector -> item.id == id }!!
    }

    ...
}
```

Y finalmente, a la hora de agregar un album a un coleccionista, se actualiza el caché para evitar una consulta a la red que actualice la información de
los álbumes de cada coleccionista:

```
class CollectorsRepository {
    ....

    suspend fun aggregateAlbum(collectorId: Int, album: Album) {
        val body = AggregateAlbum(price = 0, status = "Active")
        val albumCollector = CollectorsApi.retrofitService.aggregateAlbum(collectorId, album.id, body)
        val collectorAlbums = getCollectorAlbums(collectorId)
        val items = arrayListOf(albumCollector.album)
        items.addAll(collectorAlbums)
        CollectorsCacheManager.getInstance().addCollectorAlbums(collectorId, items)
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
