Modelo conceptual en diagrams.net:
<img width="1238" alt="image" src="https://user-images.githubusercontent.com/84475698/235266508-f566870a-37c1-446c-bac6-82720b5bf7fa.png">

[Modelado conceptual](https://app.diagrams.net/?src=about#G1D53n4v2K-k902r6Dg45zumN3NYht3YJM)


## Transformación del modelo ER a esquema relacional de la base de datos
## Paso 1: Identificar las entidades y sus atributos

* Entidades: Artista, Album, Cancion, Usuario, ListaReproduccion, DetalleListaReproduccion, Historial

* Atributos: Cada entidad tiene sus propios atributos, por ejemplo, Artista tiene id_artista, nombre y pais.


## Paso 2: Identificar las relaciones entre las entidades

Relaciones:
* Artista -> Album (1:N)
* Album -> Cancion (1:N)
* Usuario -> ListaReproduccion (1:N)
* ListaReproduccion -> DetalleListaReproduccion (1:N)
* Usuario -> Historial (1:N)
* Cancion -> DetalleListaReproduccion (N:M)


## Paso 3: Identificar las claves primarias

Claves primarias:
* Artista: id_artista
* Album: id_album
* Cancion: id_cancion
* Usuario: id_usuario
* ListaReproduccion: id_lista
* DetalleListaReproduccion: id_detalle
* Historial: id_historial


## Paso 4: Identificar las claves foráneas

Claves foráneas:
* Album: id_artista
* Cancion: id_album
* ListaReproduccion: id_usuario
* DetalleListaReproduccion: id_lista, id_cancion
* Historial: id_usuario, id_cancion

## Paso 5: Crear tablas para cada entidad y sus atributos

Tablas:
* Artista (id_artista, nombre, pais)
* Album (id_album, titulo, fecha_lanzamiento, id_artista)
* Cancion (id_cancion, titulo, duracion, id_album)
* Usuario (id_usuario, nombre, email, fecha_registro)
* ListaReproduccion (id_lista, nombre, id_usuario)
* DetalleListaReproduccion (id_detalle, id_lista, id_cancion)
* Historial (id_historial, id_usuario, id_cancion, fecha_reproduccion)


## Paso 6: Establecer las relaciones entre las tablas mediante claves primarias y foráneas

Relaciones:
* Artista -> Album (1:N)
* Artista.id_artista -> Album.id_artista
* Album -> Cancion (1:N)
* Album.id_album -> Cancion.id_album
* Usuario -> ListaReproduccion (1:N)
* Usuario.id_usuario -> ListaReproduccion.id_usuario
* ListaReproduccion -> DetalleListaReproduccion (1:N)
* ListaReproduccion.id_lista -> DetalleListaReproduccion.id_lista
* Usuario -> Historial (1:N)
* Usuario.id_usuario -> Historial.id_usuario
* Cancion -> DetalleListaReproduccion (N:M)
* Cancion.id_cancion -> DetalleListaReproduccion.id_cancion
* DetalleListaReproduccion.id_lista -> ListaReproduccion.id_lista
* Historial -> Cancion (N:1)
* Historial.id_cancion -> Cancion.id_cancion
