The very first thing that you need to do when building your application is structuring your URIs in a flexible and scalable way that is agnostic of how your application files are structured. This framework does it all for you. What you need to focus your effort on is planning where the URIs should go.

## Defining Routes
A route file is provided for you `/application/config/routing/web.php`. This is where your routes should be defined. There are 4 route methods available
```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::delete($uri, $callback);
```

## "Hello World" Route
The most basic route provides a simple way to execute any method (through Closure) upon the definition of the route.
```php
Route::get('helloworld', function() {
  echo 'Hello World';
});
```
You should be able to access it by navigating to `http://your-app/helloworld` in your browser. If you have not changed the name of the app folder `mvc` then you could use `http://localhost/mvc/helloworld`.

## Routing with parameters
It is not unusual to want to capture variables from the URI to act on them. For example if you want to access all the information on a specific book, you would want the URI to be `http://your-app/books/1` where `1` is the id of the book that you want.

In order to do that with this framework you need to use `{variablename}` syntax:
```php
Route::get('books/{id}', function() {
   // any code would go here
});
```
By doing so, any value that you put after `books/` will be captured and you will be able to use it in your code. So if you navigate to `http://your-app/books/1`, your code will be able to capture 1. Similarly, if you replace the one with another value, your code will be able to capture that value. Later you will learn how you can fetch this value in your code.

## Controller Routing

In an MVC structure, you most likely want to route to a controller to hand off the logic to a controller class that will handle executing that logic. In order to do this, you could define a route that will call the controller:
```php
Route::get('books', 'BookController');
```
This route will redirect all calls to `http://your-app/books` to the controller `BookController`. 

You could also specify a specific method from the `BookController` to execute:
```php
Route::get('books', 'BookController@read');
```
This route would call the method `read` from `BookController`.
Later on, you will learn how to create controllers.


