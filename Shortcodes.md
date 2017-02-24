# Contents of Page
* Play Button
* Recent Series
* Recent Speaker
* Related Links
* Series
* Sermons
* GC Sermons Search
* Shortcode Action

The plugin comes with several useful shortcodes. Each shortcode has a button for inserting/configuring the shortcode via a configuration modal. All shortcodes also have an equivalent action which is explained towards the end of this page.

At the bottom, I'll demonstrate how to set up a sermon series archive using the shortcodes on a page.

#### Play Button Shortcode
`[sermon_play_button]`

Outputs a button to open the Sermon video in a modal.

#### Recent Series Shortcode
`[gc_recent_series]`

Output a list of most recent Sermon Series.

#### Recent Speaker Shortcode
`[gc_recent_speaker]`

Output a list of most recent Speakers.

#### Related Links Shortcode
`[gc_related_links]`

Outputs the list of related links associated with a sermon.

#### Series Shortcode
`[gc_video_player]`

Outputs the video player associated with a sermon.

#### Sermons Shortcode
`[gc_audio_player]`

Outputs the audio player associated with a sermon.

#### Series Shortcode
`[gc_series]`

Outputs a paginated list of all Sermon Series, in reverse chronological order.

#### Sermons Shortcode
`[gc_sermons]`

Flexible shortcode which outputs a paginated list of all sermons, optionally filtered by Sermon Series or Speaker.

#### GC Sermons Search
`[gc_sermons_search]`

Outputs a search form specifically for searching sermons, sermon series, or both.

##### Parameters:
```php
'search'           => '',
'per_page'         => 10,
'content'          => 'excerpt',
'remove_thumbnail' => false,
'thumbnail_size'   => 'medium',
'number_columns'   => 2,
```

###### Sermon Specific:
```php
'list_offset'       => 0,
'wrap_classes'      => '',
'remove_pagination' => false,
'related_speaker'   => 0,
'related_series'    => 0,
```

###### Series Specific:
```php
'remove_description' => true,
'sermon_search_args' => array(),
'series_search_args' => array(),
```

### Shortcode Actions

All shortcodes have an equivalent action, so instead of using `do_shortcode()` in your theme, you can call `do_action()`. For example, to output the 8 most recent Sermons in the same Sermon Series, you could put the following in your single template file below the `the_content()` call:

```php
<?php do_action( 'gc_sermons', array(
	'per_page'       => 8,
	'related_series' => 'this',
	'content'        => '',
	'thumbnail_size' => 'medium',
	'number_columns' => 4,
) ); ?>
```

### Series Archive Page - Using the shortcodes

If you wanted to set up a series archive page, you could do something like this. _Note:_ ideally you would put the styles in your theme's stylesheet.

```html
<style type="text/css" media="screen">
.current-series .gc-item-link {
	float: left;
	width: 50%;
	margin-right: 1em;
	display: block;
}	
</style>
<h3>Current Series</h3>
[gc_recent_series recent="recent" remove_thumbnail=false remove_description=false wrap_classes="current-series"]

[gc_series per_page="12" remove_dates=false remove_thumbnail=false thumbnail_size="medium" number_columns="3" list_offset="1" wrap_classes="other-series" remove_pagination=false]
```
