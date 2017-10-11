__This is a optional step and a personal preference. You can organize your files and directories inside your theme as you find most convenient for your project.__

![](https://i.imgur.com/kumNfgb.png)

A lo largo de los años he trabajado usando diferentes tipos de organización para los archivos de mis themes. Y, aunque aún a día de hoy sigo probando diferentes métodos, a continuación voy a tratar de explicar el que hasta ahora me parece mas organizado.

La filosofía general de este método consiste básicamente en separar cada característica del proyecto en archivos php diferentes, nombrarlos de una manera descriptiva y agrupar estos archivos en directorios que a su vez esten organizados siguiendo un orden que permita mostrar de un vistazo que parte de la estructura del proyecto tocan.

## Adding Features
_Llamamos feature a cualquier porción de código que añada una nueva funcionalidad a nuestro proyecto_

Por ejemplo, si hemos creado una característica que habilita la navegación AJAX en todo el site, esta irá en el directorio siguiente:

    YourTheme/theme-features/site-ajax-navigation/site-ajax-navigation.php

Nótese como el directorio **site-ajax-navigation** y el archivo **site-ajax-navigation.php** comparten el mismo nombre, esto debe ser así en todos los directorios de cada feature y nos ayuda a identificar qué archivo es el index de la característica y por lo tanto qué archivo debemos llamar cuando carguemos la característica a través de Kohette WP Framework (veremos esto mas adelante).

Hemos metido la feature "AJAX Navigation" en la carpeta theme-features porque es una característica muy general que afecta a todo el site/theme. Ahora imaginemos que hemos creado un sistema que permite añadir video covers a un post y al cual, en un alarde de originalidad, hemos llamado "Video Covers". Utilizando nuestro método, el archivo donde tendremos el código de esta feature irá en el siguiente directorio:

    YourTheme/post-types/post/post-features/post-video-covers/post-video-covers.php

*NOTE: Hemos utilizado el directorio "post-types" para agrupar en el mismo directorio otros post types que podamos crear mas adelante, y aunque un post no es técnicamente un post_type lo metemos en la misma carpeta por comodidad. Si mas adelante añadimos features para paginas también podemos crear un directorio "pages" dentro de "post-types".*

Puede que también creemos taxonomías personalizadas, en tal caso la ruta seria de este estilo:

    YourTheme/taxonomies/mytaxonomy/mytaxonomy-features/mytaxonomy-superfeature/mytaxonomy-superfeature.php

## Adding Functions

De la misma manera que añadimos funcionalidades para nuestro proyecto, en algún punto necesitaremos definir funciones. En lugar de declarar estas funciones directamente en el archivo functions.php vamos a crear una especie de functions.php para cada objeto que guardaremos dentro de su correspondiente directorio y ahí definiremos todas las funciones que guarden relación con dicho objeto. Por lo tanto, las funciones que creemos con relación a los posts irán en:

    YourTheme/post-types/post/post-functions.php