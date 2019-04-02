## Routing

The very first thing that you need to do when building your application is structuring your URIs in a flexible and scalable way that is agnostic of how your application files are structured. This framework does it all for you. What you need to focus your effort on is planning where the URIs should go.

### Defining Routes
A route file is provided for you `/application/config/routing/web.php`. This is where your routes should be defined. There are 4 route methods available
```php

```

### "Hello World" Route
The most basic route provides a simple way to execute any method (through Closure) upon the definition of the route.
```php
Route::get('helloworld', function() {
  echo 'Hello World';
});
```