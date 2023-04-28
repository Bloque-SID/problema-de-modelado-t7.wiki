# Plataforma de streaming de música

El diseño incluye varias entidades principales y secundarias con atributos específicos para cada una.
Cuenta con entidades principales, las cuales son: Usuarios, Canciones, Álbumes y Artistas. Cada una de estas entidades tiene atributos como ID, nombre, fecha de lanzamiento y popularidad. También hay entidades secundarias como Listas de reproducción y Seguimiento de reproducciones, que tienen atributos como ID, nombre y fecha de creación.

El diseño también incluye relaciones entre las entidades, como la relación “Posee” entre Usuarios y Listas de reproducción y la relación “Pertenece a” entre Canciones y Álbumes. También hay una relación con grado tres llamada “Incluye” que relaciona las entidades Listas de reproducción, Canciones y Usuarios.

Este diseño de la plataforma de música proporciona una estructura para almacenar y organizar la información en una plataforma de streaming de música.

## Descripción de las entidades principales:

| Entidad | Atributos |
| --- | --- |
| Usuarios | ID de usuario, nombre de usuario, contraseña, correo electrónico, fecha de registro, suscripción activa (Sí/No), tipo de suscripción (Gratuita, Premium), fecha de caducidad de la suscripción |
| Canciones | ID de canción, título de la canción, artista, género, fecha de lanzamiento, duración, popularidad, ID del álbum, ID del artista |
| Álbumes | ID del álbum, título del álbum, artista, género, fecha de lanzamiento, popularidad, número de canciones, duración total del álbum |
| Artistas | ID del artista, nombre del artista, género, fecha de nacimiento, lugar de nacimiento, popularidad |

## Descripción secundarias:

| Entidad | Atributos |
| --- | --- |
| Listas de reproducción | ID de la lista de reproducción, nombre de la lista de reproducción, descripción, fecha de creación, popularidad |
| Seguimiento de reproducciones | ID del seguimiento, ID de usuario, ID de canción, fecha de reproducción |


## Descripción débil: 

| Entidad | Atributos |
| --- | --- |
| Comentarios | ID del comentario, ID de usuario, ID de canción, texto del comentario, fecha de publicación |

## Resumen de relaciones

| Entidad 1 | Entidad 2 | Relación | Entidad Intermedia |
| --- | --- | --- | --- |
| Usuario | Lista de Reproducción | 1:N | - |
| Artista | Álbum | 1:N | - |
| Álbum | Canción | 1:N | - |
| Lista de Reproducción | Canción | N:M | Canciones en Lista de Reproducción |
| Usuario | Canción | N:M | Comentarios |
| Canción | Álbum y Sencillo | Grado tres | Canciones en Álbum y Canciones en Sencillo |
| Canción | Artista | N:M | Interpretaciones |


## Resumen de atributos:

| Atributo | Entidad | Tipo de dato |
| --- | --- | --- |
| id | Usuario | Entero |
| nombre | Usuario | Texto |
| correo electrónico | Usuario | Texto |
| id | Lista de Reproducción | Entero |
| nombre | Lista de Reproducción | Texto |
| id_usuario | Lista de Reproducción | Entero |
| id | Artista | Entero |
| nombre | Artista | Texto |
| id | Álbum | Entero |
| título | Álbum | Texto |
| fecha de lanzamiento | Álbum | Fecha |
| id_artista | Álbum | Entero |
| id | Canción | Entero |
| título | Canción | Texto |
| duración | Canción | Tiempo |
| id_álbum | Canción | Entero |
| id_sencillo | Canción | Entero |
| id_lista_de_reproducción | Canciones en Lista de Reproducción | Entero |
| id_canción | Canciones en Lista de Reproducción | Entero |
| veces_agregada_a_lista_de_reproducción  | Canciones en Lista de Reproducción  | Entero  |
| id_usuario  | Comentarios  | Entero  |
| id_canción  | Comentarios  | Entero  |
| contenido_del_comentario  | Comentarios  | Texto  |
| fecha_de_creación_del_comentario  | Comentarios  | Fecha  |
| posición_en_el_álbum  | Canciones en Álbum  | Entero  |
| fecha_de_lanzamiento_del_sencillo  | Canciones en Sencillo  |--------------------------------------------------------------------------

