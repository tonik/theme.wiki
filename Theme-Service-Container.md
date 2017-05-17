The `Tonik\Gin\Foundation\Theme` class is a backbone of the theme and fulfills the services container role. Utilizes a [singleton pattern](//en.wikipedia.org/wiki/Singleton_pattern), so every time you initiate it you will receive the same object.

## Usage

### Initializing theme container

```php
use Tonik\Gin\Foundation\Theme;

$theme = new Theme();
``` 

### Binding services in the container

#### Binding values

```php
$theme->bind('service', 'value');
``` 

#### Binding instances

```php
use Tonik\Gin\Foundation\Config;

$theme->bind('service', new Config());
``` 

#### Binding closures

```php
use Tonik\Gin\Foundation\Config;

$theme->bind('service', function () {
    return 'closure';
});
```

### Resolving services from the container

```php
$theme->get('service');
``` 