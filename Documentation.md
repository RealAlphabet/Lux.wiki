## Summary

* [File structure](#file-structure)
* [Routing](#routing)
* [Responses](#responses)
* [Views](#views)
* [Database](#database)  
　

## File structure

* **src**  
  *Framework sources directory.*

* **app**  
  *Routes and controllers directory.*

* **public**  
  *Assets directory, robots.txt, sitemap.xml, styles, scripts.*

* **storage**  
  *Compiled routes and template directory.*

* **views**  
  *Templates directory.*  
　

## Routing

For the regulars of [Laravel](https://github.com/laravel/laravel) don't worry. Lux router operate in the same way.  
To start, open `app/routes.php` file.

```PHP
Router::view('/', 'welcome');
```

In this example, the base path of the website return the render of the welcome view.  
This is a shortcut to.

```PHP
Router::get('/', function() {
    return View::render('welcome');
});
```

As you can see, it's better to use `Router::view`.

***

You probably want to use some arguments in your routes.
I'll let you study this.

```PHP
Router::get('/users/:id', function($id) {
    return "User $id requested.";
});
```
One more difference with [Laravel](https://github.com/laravel/laravel). Routes parameters are inspired by the NodeJS [Express](https://github.com/expressjs/express) framework.
　

## Responses

*To complete*  
　

## Views

*To complete*  