The `Tonik\Gin\Foundation\Theme` class is a backbone of the theme and fulfills the services container role. Utilizes a [singleton pattern](//en.wikipedia.org/wiki/Singleton_pattern), so every time you initiate it you will receive the same object.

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