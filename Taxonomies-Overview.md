The Sermon post-type is complemented with several taxonomies:

### Sermon Series

Associate your sermons with a series. Sermon Series has fields for name, description, and image. When a sermon does not have a featured image set, it will fall back to the series image.

**Note:** to disable the fallback, you can use the filter:

```php
add_filter( 'gc_do_sermon_series_fallback_image', '__return_false' );
```

### Speaker

Associate your sermons with a speaker. Speaker has fields for name, description, and avatar. Also has the ability to associate a speaker to an existing WordPress user. If the [GC Staff](https://github.com/jtsternberg/GC-Staff) plugin is installed, this field is replaced with the ability to associate the speaker with a staff member. Either way, if the speaker is associated, the speaker description/avatar will fall-back to the WordPress user or staff member fields.

### Topic

Associate your sermon's with hierarchial topics.

### Tag

Associate your sermon's with tags.

### Scripture

Associate your sermon's with scripture references. 
