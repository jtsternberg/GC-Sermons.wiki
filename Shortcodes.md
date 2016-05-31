The plugin comes with several useful shortcodes. At the bottom, I'll demonstrate how to set up a sermon series archive.

#### `'sermon_play_button'` - Play Button Shortcode

Outputs a button to open the Sermon video in a modal.

####  `'gc_recent_series'` - Recent Series Shortcode

Output a list of most recent Sermon Series.

####  `'gc_recent_speaker'` - Recent Speaker Shortcode

Output a list of most recent Speakers.

####  `'gc_related_links'` - Related Links Shortcode

Outputs the list of related links associated with a sermon.

####  `'gc_video_player'` - Series Shortcode

Outputs the video player associated with a sermon.

####  `'gc_audio_player'` - Sermons Shortcode

Outputs the audio player associated with a sermon.

####  `'gc_series'` - Series Shortcode

Outputs a paginated list of all Sermon Series, in reverse chronological order.

####  `'gc_sermons'` - Sermons Shortcode

Flexible shortcode which outputs a paginated list of all sermons, optionally filtered by Sermon Series or Speaker.

### Shortcode Actions

All shortcodes have an equivelant action, so instead of using `do_shortcode()` in your theme, you can call `do_action()`. For example, to output the 8 most recent Sermons in the same Sermon Series, you could put the following in your single template file below the `the_content()` call:

```php
do_action( 'gc_sermons', array(
	'per_page' => 8,
	'related_series' => 'this',
	'content' => '',
	'thumbnail_size' => 'medium',
	'number_columns' => 4,
) );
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
