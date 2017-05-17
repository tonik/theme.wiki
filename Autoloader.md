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

#### `tonik\gin\autoloader\before_load`

```php
add_action('tonik\gin\autoloader\before_load', function() {
  // logic fired before requiring listet components
});
```

#### `tonik\gin\autoloader\after_load`

```php
add_action('tonik\gin\autoloader\after_load', function() {
  // logic fired after requiring listet components
});
```