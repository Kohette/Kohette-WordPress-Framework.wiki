La función ktt_var_name es una de las piedras angulares de Kohette WP Framework.

Esta función se encarga simplemente de añadir un prefijo a todas las variables que identifica dicha variable con el theme. De esta manera el core de Kohette WP Framework es capaz de identificar todas las variables de la ddbb que están vinculadas con tu theme.

Esto es especialmente util para añadir postmetas a cualquier post, category, post_type, etc. Si por ejemplo queremos añadir el postmeta "mycustomvar" con el valor "test" al post con ID 255 lo haremos de la siguiente manera:

    add_post_meta(255, ktt_var_name("mycustomvar"), "test");
    // or
    update_post_meta(255, ktt_var_name("mycustomvar"), "test");

De esta manera Kohette Framework se encargará de añadir este postmeta por defecto como si fuera uno mas de sus atributos (post_title, post_description, etc) cada vez que tengamos un objeto $post. Si queremos mostrar el postmeta del ejemplo tan solo tendremos que escribir lo siguiente:

    <?php echo $post->mycustomvar;?>
    // this print "test"

Si la usas correctamente, esta función puede ahorrarte mucho tiempo y líneas de código a la hora de trabajar con metas.

### Personal recomendation.
Es recomendable utilizar esta función para todas las variables que sean únicas de tu theme.

Para tener una mejor claridad de cada variable y mas organización, me gusta añadir siempre delante del nombre de la variable el objeto al cual va a ir vinculada:

    // add the field "mycustomvar" to a post
    add_post_meta($post_id, ktt_var_name('post_mycustomvar'), $meta_value);
    // echo $post->post_mycustomvar

    // add the field "mycustomvar" to a post_type "book"
    add_post_meta($post_id, ktt_var_name('book_mycustomvar'), $meta_value);
    // echo $post->book_mycustomvar

    // add the filed "mycustomvar" to a custom taxonomy named "product"
    add_term_meta ($term_id, ktt_var_name('product_mycustomvar'), $meta_value);
    // echo $term->book_mycustomvar

Puede parecer algo redundante a primera vista pero lo cierto es que a medida que el theme se hace mas complejo esto nos ayuda a tener una visión mas clara del objetivo de cada variable y evitamos confusiones entre variables que compartan el mismo nombre en diferentes objetos.