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

## Theme Templates

Also keep in mind that GC Sermons uses WordPress custom post-types and custom taxonomies, so you can create these templates to manage the display of the singular/archive views in your theme.

The templates do not already exist for these pages, to create them see the following articles on Custom Post Type templates. 

### Sermon Post Type

* [Codex docs on post-type templates](https://codex.wordpress.org/Post_Type_Templates)
* [Theme Handbook docs on post-type templates](https://developer.wordpress.org/themes/template-files-section/custom-post-type-template-files/)
* [Nick Schaferhoff's A Detailed Guide To WordPress Custom Page Templates at Smashing Magazine](https://www.smashingmagazine.com/2015/06/wordpress-custom-page-templates/)

*Templates*

* `single-gc-sermons.php` - Single
* `archive-gc-sermons.php` - Archive

### Taxonomies

* [Theme Handbook docs on taxonomy templates](https://developer.wordpress.org/themes/template-files-section/taxonomy-templates/)

*Sermon Series Templates*

* `taxonomy-gc-sermon-series-{term}.php` - Single Term Archive
* `taxonomy-gc-sermon-series.php` - All Terms Archive

*Speaker Templates*

* `taxonomy-gcs-speaker-{term}.php` - Single Term Archive
* `taxonomy-gcs-speaker.php` - All Terms Archive

*Topic Templates*

* `taxonomy-gcs-topic-{term}.php` - Single Term Archive
* `taxonomy-gcs-topic.php` - All Terms Archive

*Tag Templates*

* `taxonomy-gcs-tag-{term}.php` - Single Term Archive
* `taxonomy-gcs-tag.php` - All Terms Archive

*Scripture Templates*

* `taxonomy-gcs-scripture-{term}.php` - Single Term Archive
* `taxonomy-gcs-scripture.php` - All Terms Archive
