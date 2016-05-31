Everything in the [`/templates` directory](https://github.com/jtsternberg/GC-Sermons/tree/master/templates) can be overridden by your theme, by copying the file to a `/gc-sermons` directory in your theme.

If you prefer using filters, the template loader has a filter for the arguments passed to the template, `"template_args_for_{$template_file_name}"`, as well as filters the result of the template output, `"template_output_for_{$template_file_name}"`.

For instance, if you wanted to change the "Related Links" list to an ordered list: 

```php
function gc_related_links_maybe_ol( $output ) {
	// Only make an ordered list on singular sermons.
	if ( is_singular( gc_sermons()->sermons->post_type() ) ) {
		$output = str_replace( array( '<ul', '</ul' ), array( '<ol', '</ol' ), $output );
	}
	return $output;
}
add_filter( 'template_output_for_related-links.php', 'gc_related_links_maybe_ol' );
```
