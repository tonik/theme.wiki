The `Tonik\Gin\Asset\Asset` class provides simple API for retrieving information and details about project asset files. You can easily pull they URLs, directory paths or check if actually exist.

## Usage

#### Initializing asset

```php
use Tonik\Gin\Asset\Asset;

$config = new Config([
    'paths' => [
        'directory' => get_template_directory(),
        'uri' => get_template_directory_uri(),
    ]
]);

$asset = new Asset($config);

// $asset: class Tonik\Gin\Asset\Asset()
``` 