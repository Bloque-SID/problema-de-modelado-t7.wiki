# Plataforma de streaming de música

El diseño incluye varias entidades principales y secundarias con atributos específicos para cada una.
Cuenta con entidades principales, las cuales son: Usuarios, Canciones, Álbumes y Artistas. Cada una de estas entidades tiene atributos como ID, nombre, fecha de lanzamiento y popularidad. También hay entidades secundarias como Listas de reproducción y Seguimiento de reproducciones, que tienen atributos como ID, nombre y fecha de creación.

El diseño también incluye relaciones entre las entidades, como la relación “Posee” entre Usuarios y Listas de reproducción y la relación “Pertenece a” entre Canciones y Álbumes. También hay una relación con grado tres llamada “Incluye” que relaciona las entidades Listas de reproducción, Canciones y Usuarios.

Este diseño de la plataforma de música proporciona una estructura para almacenar y organizar la información en una plataforma de streaming de música.

## Descripción de las entidades principales:

“Usuarios” tiene atributos como ID de usuario, nombre de usuario, contraseña, correo electrónico, fecha de registro, suscripción activa (Sí/No), tipo de suscripción (Gratuita, Premium) y fecha de caducidad de la suscripción. Esta entidad almacena información sobre los usuarios registrados en la plataforma.

“Álbumes” tiene atributos como ID del álbum, título del álbum, artista, género, fecha de lanzamiento, popularidad, número de canciones y duración total del álbum. Esta entidad almacena información sobre los álbumes disponibles en la plataforma.

“Artistas” tiene atributos como ID del artista, nombre del artista, género, fecha de nacimiento, lugar de nacimiento y popularidad. Esta entidad almacena información sobre los artistas cuyas canciones están disponibles en la plataforma.

## Descripción secundarias:

“Listas de reproducción” tiene atributos como ID de la lista de reproducción, nombre de la lista de reproducción, descripción, fecha de creación y popularidad. Esta entidad almacena información sobre las listas de reproducción creadas por los usuarios en la plataforma.

“Seguimiento de reproducciones” tiene atributos como ID del seguimiento, ID de usuario, ID de canción y fecha de reproducción. Esta entidad almacena información sobre las reproducciones de canciones por parte de los usuarios en la plataforma.

## Descripción débil: 

"Comentarios” tiene atributos como ID del comentario, ID de usuario, ID de canción, texto del comentario y fecha de publicación. Esta entidad almacena información sobre los comentarios dejados por los usuarios en las canciones en la plataforma.


