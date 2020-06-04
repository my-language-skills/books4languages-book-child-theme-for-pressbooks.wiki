Welcome to the books4languages-book-child-theme-for-pressbooks wiki!

https://developer.wordpress.org/reference/functions/set_transient/



// https://dashboard.popupsmart.com/dashboard
		if(strpos($_SERVER['REQUEST_URI'], 'english') !== false && !is_user_logged_in() && is_single('chapter')) :

			//
		else:
			     // either in about us, or contact, or management page is in view
				?>	 <script type="text/javascript"  src="https://apiv2.popupsmart.com/api/Bundle/354620" async></script>

			<?php endif; ?>






<table>
<table align="center"><caption>Table</caption>


Future code:
	
<a href="https://example.com" target="_blank" rel="noreferrer noopener" aria-label="This is an external link (opens in a new tab)">demo link</a>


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




https://stackoverflow.com/questions/28656909/wordpress-multisite-add-function-to-functions-php-to-only-affect-1-site
<?php
function function_to_call(){

    if( get_current_blog_id() === 1 ){
        // Return something if the site ID matches the number one...
    }

    // Return something if the site ID does not match the number 1
}
add_filter( 'filter_name', 'function_to_call' );
?>

ContactForm 7
https://code.tutsplus.com/articles/optimizing-contact-form-7-for-better-performance--wp-31255




icon with text with url
 <p> <a class="ebook" href="https://open.books4languages.com/register/student/" target="_blank" title="<?php _e( 'Download available for register students', 'pressbooks-book' ); ?>">
	 <img id="ebook_icon" class="social_icon_class" src="https://i.imgur.com/vUxvbu5.png" alt="Download available for register students">
 <span class="screen-reader-text"><?php _e( 'Download available for register students', 'pressbooks-book' ); ?></span>
</a> Register for download.</p>



IMAGE INSTEAD OF DIV
https://stackoverflow.com/questions/10829675/how-to-put-an-image-in-div-with-css


https://developer.wordpress.org/reference/functions/get_post_meta/
<?php if ( get_post_meta( get_the_ID(), 'thumb', true ) ) : ?>
    <a href="<?php the_permalink() ?>" rel="bookmark">
        <img class="thumb" src="<?php echo esc_url( get_post_meta( get_the_ID(), 'thumb', true ) ); ?>" alt="<?php the_title_attribute(); ?>" />
    </a>
<?php endif; ?>



https://zeropointdevelopment.com/how-to-use-url-parameters-to-pass-data-to-wordpress/







function prefix_add_content ($content){
  if(is_single('chapter') && is_main_query()){
	$before = "This comes before the content.";
$after1 = 	'<iframe src="https://worksheet.books4languages.com/english/wp-admin/admin-ajax.php?action=h5p_embed&id=12" frameborder="0" allowfullscreen="allowfullscreen"></iframe>';
	$after = "This comes after the content (like my Podcast badge).";
	$content = $before . $content . $after1 . $after;
}
	return $content;
}
add_filter ('the_content', 'prefix_add_content');

?>



// Setting default theme for new sites
define( 'WP_DEFAULT_THEME', 'your-theme' );