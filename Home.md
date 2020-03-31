Welcome to the books4languages-book-child-theme-for-pressbooks wiki!

Future code:

Hide Summary secction

<!-- @ADDED: Hide secction if non register user -->
<?php if( !rcp_user_has_active_membership() ) : ?>
<p>Summary and other extended content is only available to registered users.</p>
<style>
.textbox.textbox--summary{ display: none; }
</style>
<?php endif; ?>


Activate for a specifical page
// wp-print integration hide exercises
global $post;

if( false !== strpos( $post->post_name, 'print' ) ) {
    // Do Things
?>
<style>
.textbox .textbox--exercise{ display: none; }
</style>
<?php
}

Mobile activation 

<!-- @ADDED: Print pages is available jus in desktop -->
<?php if ( wp_is_mobile() ) :
    /* Display and echo mobile specific stuff here */
else :
    /* Display and echo desktop stuff here */
     if(function_exists('wp_print')) { print_link(); }
endif; ?>
<!-- End of added code -->



https://developer.wordpress.org/reference/functions/is_user_logged_in/
<?php
if ( is_user_logged_in() ) {
    echo 'Welcome, registered user!';
} else {
    echo 'Welcome, visitor!';
}
?>

* https://stackoverflow.com/questions/53422512/hide-element-with-specific-css-selector-in-wordpress/53422668
* https://wordpress.stackexchange.com/questions/107532/hide-a-div-that-is-part-of-all-pages-on-one-specific-page




<style type="text/css">
YOUR CSS CODE HERE
</style>


<script type="text/javascript">
YOUR JS CODE HERE
</script>

Insertar códigos CSS y JavaScript en <head> o antes de </body>.
