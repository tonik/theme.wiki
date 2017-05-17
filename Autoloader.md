The `Tonik\Gin\Foundation\Autoloader` class helps with autoloading theme components files.

## Usage

### Initializing autoloader

```php
use Tonik\Gin\Foundation\Config;
use Tonik\Gin\Foundation\Autoloader;

$config = new Config([
    'paths' => [
        'directory' => get_template_directory(),
    ],
    'directories' => [
        'app' => 'app',
    ],
    'autoload' => [
        'Http/assets.php',
    ]
]);

$autoloader = new Autoloader($config);
``` 

### Registering autoloader and requiring listed components

```php
$autoloader->register();
```

### Getting relative path of autoloaded component

```php
$autoloader->getRelativePath('Http/assets.php');

// 'app/Http/assets.php'
```

### Getting path of autoloaded component

```php
$autoloader->getRelativePath('Http/assets.php');

// 'website/directory/app/Http/assets.php'
```

## Hooks

#### `Tonik\Gin\Foundation\Autoloader\before_load`

```php
add_action('Tonik\Gin\Foundation\Autoloader\before_load', function() {
  // logic fired before requiring listet components
});
```

#### `Tonik\Gin\Foundation\Autoloader\after_load`

```php
add_action('Tonik\Gin\Foundation\Autoloader\after_load', function() {
  // logic fired after requiring listet components
});
```