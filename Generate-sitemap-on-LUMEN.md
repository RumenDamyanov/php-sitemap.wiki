#### Example: How to generate sitemap file on Lumen

Firstly, also require `illuminate/routing` by running `composer require illuminate/routing`

Then create a helper with the following code and add it to your composer autoload or alternatively just add it to `bootstrap/app.php`:

```php
<?php

if (!function_exists('config_path'))
{
    /**
     * Get the configuration path.
     *
     * @param  string $path
     * @return string
     */
    function config_path($path = '')
    {
        return app()->basePath() . '/config' . ($path ? '/' . $path : $path);
    }
}

if (!function_exists('public_path'))
{
    /**
     * Get the public path.
     *
     * @param  string $path
     * @return string
     */
    function public_path($path = '')
    {
        return app()->basePath() . '/public' . ($path ? '/' . $path : $path);
    }
}
````

Make sure you have `$app->withFacades();` uncommented in your `bootstrap/app.php`

Add the following code to the Container Bindings section of your `bootstrap/app.php`
```php
$app->singleton(
    Illuminate\Contracts\Routing\ResponseFactory::class,
    Illuminate\Routing\ResponseFactory::class
);
```

Also in the `bootstrap/app.php`, add the following:
`$app->register(Roumen\Sitemap\SitemapServiceProvider::class);`

Create a file called `sitemap.php` within your `config` folder containing:
```php
<?php

/* Simple configuration file for Laravel Sitemap package */
return [
	'use_cache'			=> 	false,
	'cache_key'			=> 	'laravel-sitemap.' . config('app.url'),
	'cache_duration'	=> 	3600,
	'escaping'			=> 	true,
	'use_limit_size'	=> 	false,
	'max_size'			=> 	null,
	'use_styles'		=> 	true,
	'styles_location'	=> 	null,
];
```

Finally, add the following to your `routes/web.php`

```php
$app->get('mysitemap', function(){

    // create new sitemap object
    $sitemap = app()->make("sitemap");

    // add items to the sitemap (url, date, priority, freq)
    $sitemap->add(\URL::to(), '2012-08-25T20:10:00+02:00', '1.0', 'daily');
    $sitemap->add(\URL::to('page'), '2012-08-26T12:30:00+02:00', '0.9', 'monthly');

    // get all posts from db
    $posts = \DB::table('posts')->orderBy('created_at', 'desc')->get();

    // add every post to the sitemap
    foreach ($posts as $post)
    {
        $sitemap->add($post->slug, $post->modified, $post->priority, $post->freq);
    }

    // generate your sitemap (format, filename)
    $sitemap->store('xml', 'mysitemap');
    // this will generate file mysitemap.xml to your public folder

});