
## Create admin pages, menus and submenus

Para crear un menú que se muestre en el sidebar de la administración de nuestro theme tan solo deberemos utilizar un array con argumentos y crear una nueva instancia de la clase KTT_admin_menu. En el siguiente ejemplo vamos a crear el menu "Theme options".

        $args = array();
        $args['id']             = 'theme-options';
        $args['page_title']     = 'Theme Options';
        $args['menu_title']     = 'Theme options';
        $args['page']           = 'Callback_function'; // function encargada de mostrar una página, podemos dejarlo en blanco.

        $new_admin_page         = new KTT_admin_menu($args); // create the admin page / menu

_NOTE: The admin page "Theme options" is created by default if you call the function "create_theme_options_page" in the framework class._

Una vez creado el menu podremos añadir submenus para organizar diferentes secciones. En el siguiente ejemplo se muestra como añadir un submenu al menu que acabamos de crear:
        

        $args = array();
        $args['id']                 = ktt_var_name('settings-page-test');
        $args['page_title']         = 'Title of the page';
        $args['page_description']   = __('this is the page description', THEME_TEXTDOMAIN);
        $args['menu_title']         = 'Test page';
        $args['menu_order']         = 3; // priority/position
        $args['parent']             = 'theme-options'; ///!\ this is the id of the Menu!

        // Create the submenu
        $new_admin_submenu          = new KTT_admin_submenu($args);

## Create settings / options in submenu pages

Ya sabemos como crear menus y submenus en la administración de WordPress en nuestro theme. Ahora necesitamos llenar esas páginas con opciones que permitan al usuario cambiar y configurar el theme. Para ello vamos a crear una serie de opciones en nuestra recién creada "test page". La primera opción será un text input, la segunda será un textarea y la tercera un color input:

        $args                           = array();
        $args['option_id']              = ktt_var_name('text-input-example');
        $args['option_name']            = 'Text input!';
        $args['option_label']           = 'Option Label';
        $args['option_description']     = 'Option description';
        $args['option_type']            = 'text';
        $args['option_priority']        = 1;
        $args['option_page']            = ktt_var_name('settings-page-test'); // the ID of the "test page"

        $KTT_new_setting = new KTT_new_setting($args);




        $args                           = array();
        $args['option_id']              = ktt_var_name('textarea-input-example');
        $args['option_name']            = 'Textarea option!';
        $args['option_label']           = 'Option Label';
        $args['option_description']     = 'Option description';
        $args['option_type']            = 'wp_editor';
        $args['option_priority']        = 2;
        $args['option_page']            = ktt_var_name('settings-page-test'); // the ID of the "test page"

        $KTT_new_setting = new KTT_new_setting($args);




        $args                           = array();
        $args['option_id']              = ktt_var_name('color-input-example');
        $args['option_name']            = 'Color';
        $args['option_label']           = 'Option Label';
        $args['option_description']     = 'Option description';
        $args['option_type']            = 'color';
        $args['option_priority']        = 3;
        $args['option_page']            = ktt_var_name('settings-page-test'); // the ID of the "test page"

        $KTT_new_setting = new KTT_new_setting($args);
 

Si todo ha salido correctamente veremos estas opciones en nuestras páginas de administración:


-- create options fields in settings pages
-- create metaboxes
-- create bulk actions
-- user usermetas
-- term metas
-- post metas
-- url catcher