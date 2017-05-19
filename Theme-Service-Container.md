The `Tonik\Gin\Foundation\Theme` class is a backbone of the theme and fulfills the services container role. Utilizes a [singleton pattern](//en.wikipedia.org/wiki/Singleton_pattern), so every time you initiate it you will receive the same object.

## Usage

### Initializing theme container

```php
use Tonik\Gin\Foundation\Theme;

$theme = new Theme;
``` 

### Binding services in the container

To bind a value inside container simply call `bind` or `factory` method with a binding name as the first parameter. The second argument should be a closure which returns desired value.  

```php
use Tonik\Gin\Foundation\Config;

$theme->bind('basic', function() {
    return 'value';
});
```

#### Binding singletons

Use `bind` method to create singleton service. You will receive the same instance of service every time you resolve it from the container.

```php
use Tonik\Gin\Foundation\Config;

$theme->bind('singleton', function(Theme $theme) {
    return new Config(['option' => 'value']);
});
``` 

#### Binding factories

The `factory` method allows you to create which returns you a new instance of service on every resolving. 

```php
$theme->factory('instance', function () {
    return new Config(['option' => 'value']);
});
```

### Resolving services from the container

Run `get` method with service name as an argument to resolve previously bounded value out of the container.

```php
$theme->get('service');
``` 