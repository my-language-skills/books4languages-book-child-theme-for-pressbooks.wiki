Welcome to the books4languages-book-child-theme-for-pressbooks wiki!

Future code:
<?php if( !rcp_user_has_active_membership() ) : ?>
<p>Summary and other extended content is only available to registered users.</p>
<style>
.textbox.textbox--summary{ display: none; }
</style>
<?php endif; ?>

* https://stackoverflow.com/questions/53422512/hide-element-with-specific-css-selector-in-wordpress/53422668
* https://wordpress.stackexchange.com/questions/107532/hide-a-div-that-is-part-of-all-pages-on-one-specific-page
