The `Tonik\Gin\Foundation\Theme` class is a backbone of the theme and fulfills the services container role. Utilizes a [singleton pattern](//en.wikipedia.org/wiki/Singleton_pattern), so every time you initiate it you will receive the same object.

## Usage

### Initializing theme container

```php
use Tonik\Gin\Foundation\Theme;

$theme = new Theme();
``` 

### Binding services in the container

#### Binding values

To bind a value inside container simply call `bind` method with a binding name as the first argument. Value will be stored in a container under this name. 

```php
$theme->bind('service', 'value');
``` 

#### Binding instances

Of course, you can also bind instances of the classes. 

```php
$theme->bind('service', new Config());
``` 

#### Binding closures

Give anonymous functions to create a lazy binding. Closure bindings are executed only when resolving from the container.

```php
$theme->bind('service', function () {
    return 'closure';
});
```

### Resolving services from the container

Run `get` method with service name as an argument to resolve previously bounded value out of the container.

```php
$theme->get('service');
``` 