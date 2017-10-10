## Installation

Para instalar Kohette WP Framework en tu theme solo tienes que seguir los siguientes pasos:

1. Una vez descargado Kohette WP Framework, busca la carpeta **kohette-framework**, cópiala y pégala dentro del directorio de tu theme.

2. Edita el archivo **functions.php** de tu theme para incluir Kohette WP Framework

    `require_once('kohette-framework/kohette-framework.php');`

Después de estos dos pasos Kohette WP Framework estará disponible para ser utilizado en tu theme, pero para ello antes hay que configurar la clase kohette_framework que se encarga de activar todas las funcionalidades del framework. Para ello, sin salir del archivo functions.php, declaramos una instancia de la clase kohette_framework justo debajo del código del paso 2:

    /**    
    * Create a kohette framework object
    */
    $theme = new kohette_framework($theme_config);

Y después activamos el framework gracias a la función start_kohette_framework que se encarga de iniciar todas las dependencias y configuración del framework en el theme.

    /**
    * Start/Load the framework
    */
    $theme->start_kohette_framework();

Ahora ya tienes Kohette WP Framework activo y puedes usar sus funciones y atajos para desarrollar el theme.