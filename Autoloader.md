The `Tonik\Gin\Foundation\Autoloader` class helps with autoloading theme components files.

## Usage

#### Initializing autoloader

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
        'file/to/load.php',
    ]
]);

$asset = new Autoloader($config);
``` 