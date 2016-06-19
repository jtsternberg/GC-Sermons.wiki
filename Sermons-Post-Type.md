The sermon post type is the center of this plugin's functionality. The post-type has several [associated taxonomies](/jtsternberg/GC-Sermons/wiki/Taxonomies-Overview) and [custom fields](/jtsternberg/GC-Sermons/wiki/Custom-Fields-Overview) for building out your sermon archive.

To truly take advantage of the sermons post-type, GC Sermons comes with a `GCS_Sermon_Post` `WP_Post` wrapper class specifically for posts in the Sermon post-type. You can get an instance of this class using the `gc_get_sermon_post( $post_id )` helper function. This instance provides a lot of the functionality of this plugin in one object.

### Documentation

First, get the Sermon object:

```php
$sermon = gc_get_sermon_post( $sermon_post_id );

// $sermon->ID, $sermon->post_name,  $sermon->post_date, etc,
// all work as normal WP_Post parameters 
```
Now that you have the Sermon object:

###### Wrapper for `wp_oembed_get`/`wp_video_shortcode`

 * `$args` Param: Optional. Args are passed to either `WP_Embed::shortcode()`, or `wp_video_shortcode()`.
 * **Returns:** The video player if successful.

```php
$video_player = $sermon->get_video_player( $args = array() );
```

###### Wrapper for `wp_audio_shortcode`

 * **Returns:** The audio player if successful.

```php
$audio_player = $sermon->get_audio_player();
```

###### Wrapper for `get_permalink`.

 * **Returns:** Sermon post permalink.

```php
$permalink = $sermon->permalink();
```

###### Wrapper for `get_the_title`.

 * **Returns:** Sermon post title.

```php
$title = $sermon->title();
```

###### Wrapper for `the_excerpt`. Returns value. Must be used in loop.

 * **Returns:** Sermon post excerpt.

```php
$excerpt = $sermon->loop_excerpt();
```

###### Wrapper for `get_the_post_thumbnail` which stores the results to the object

 * `$size` Param: Optional. Image size to use. Accepts any valid image size, or an array of width and height values in pixels (in that order). Default 'full'.
 * `$attr` Param: Optional. Query string or array of attributes. Default empty.
 * **Returns:** The post thumbnail image tag.

```php
$featured_image = $sermon->featured_image( $size = 'full', $attr = '' );
```

###### Wrapper for `get_post_thumbnail_id`
 
 * **Returns:** Post thumbnail ID or empty string.

```php
$featured_image_id = $sermon->featured_image_id();
```

###### Get the series image.

 * `$size` Param:  Optional. Image size to use. Accepts any valid image size, or an array of width and height values in pixels (in that order). Default 'full'.
 * `$attr` Param: Optional. Query string or array of attributes. Default empty.
 * **Returns:** The series image tag.

```php
$series_image = $sermon->series_image( $size = 'full', $attr = '' );
```

###### Get single speaker for this sermon

 * `$args` Param: to pass to `GCS_Taxonomies_Base::get()`
 * **Returns:** Speaker term object.

```php
$speaker = $sermon->get_speaker( $args = array() );
```

###### Get single series for this sermon
 
 * `$args` Param: to pass to `GCS_Taxonomies_Base::get()`
 * **Returns:** Series term object.

```php
$series = $sermon->get_series( $args = array() );
```

###### Get other sermons in the same series.

 * `$args` Param: Array of `WP_Query` arguments.
 * **Returns:** `WP_Query` instance if successful.

```php
$others_in_series = $sermon->get_others_in_series( $args = array() );
```

###### Get other sermons by the same speaker.

 * `$args` Param: Array of `WP_Query` arguments.
 * **Returns:** `WP_Query` instance if successful.

```php
$others_by_speaker = $sermon->get_others_by_speaker( $args = array() );
```

###### Wrapper for `get_the_terms` for the series taxonomy
 
 * **Returns:** Array of series terms

```php
$series = $sermon->series();
```

###### Wrapper for `get_the_terms` for the speaker taxonomy
 
 * **Returns:** Array of speaker terms

```php
$speakers = $sermon->speakers();
```

###### Wrapper for `get_the_terms` for the topic taxonomy
 
 * **Returns:** Array of topic terms

```php
$topics = $sermon->topics();
```

###### Wrapper for `get_the_terms` for the tag taxonomy
 
 * **Returns:** Array of tag terms

```php
$tags = $sermon->tags();
```

###### Wrapper for `get_post_meta`
 
 * `$key` Param: Meta key
 * **Returns:** Value of post meta

```php
$meta = $sermon->get_meta( $key );
```
