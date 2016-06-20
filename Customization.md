The plugin is customization friendly, and nearly anything can be changed using a well-placed filter.

### Change a taxonomy rewrite slug
---

The plugin sets up the permalinks and rewrite slugs using a pretty standard naming convention for items, but you can modify to fit your church/data.

For example, you could change the series link from `/sermon-series/series-name` to `/series/series-name` with this filter:

```php
function gc_series_tax_rewrite_override( $args ) {
	$args['arg_overrides']['rewrite']['slug'] = 'series';

	return $args;
}
add_filter( 'gcs_taxonomies_series', 'gc_series_tax_rewrite_override' );
```

_Keep in mind, if you change the rewrite/slugs, you will need to reset your site's permalinks by visiting the permalinks page._

The other taxonomy filters are:

* `'gcs_taxonomies_speaker'`
* `'gcs_taxonomies_tag'`
* `'gcs_taxonomies_topic'`
* `'gcs_taxonomies_scripture'`

### Change Sermon Post Type Name
---

To change the name from Sermons to Messages:

```php
function gc_sermon_name_override( $args ) {
	$args['singular'] = 'Message';
	$args['plural'] = 'Messages';
	$args['arg_overrides']['rewrite']['slug'] = 'message';

	return $args;
}
add_filter( 'gcs_post_types_sermon', 'gc_sermon_name_override' );
```
### Additional Notes
You may need to put these functions inside of the mu-plugins (must use plugins) folder - e.g., /wp-content/mu-plugins/

There is no specific naming you need to follow, something logical might be gc-override-functions.php

### Add a [CMB2](https://github.com/WebDevStudios/CMB2) field to one of the registered metaboxes
---

The plugin uses CMB2 to register the fields. It includes a few handy filters which allow you to modify the fields before they are registered.

If you do not plan on using the [GC-Staff](https://github.com/jtsternberg/GC-Staff) plugin (which has a "position" taxonomy), you can add a "Position" (Pastor, Guest Speaker, Youth Pastor, etc) text input for your speakers. To do so:

```php
function gc_speaker_fields_add_position( $args ) {
	$args['fields']['gc_speaker_postion'] = array(
		'id'   => 'gc_speaker_postion',
		'name' => 'Speaker\'s Position',
		'desc' => 'What is this speaker\'s position at your church (e.g. "Guest Speaker")?',
		'type' => 'text',
		'attributes' => array(
			'placeholder' => 'Pastor',
		),
	);

	return $args;
}
add_filter( 'gcs_cmb2_box_args_speaker_gc_sermon_speaker_metabox', array( $this, 'gc_speaker_fields_add_position' ) );
```

_For more documentation on CMB2 Fields, [see the wiki](https://github.com/WebDevStudios/CMB2/wiki)._
