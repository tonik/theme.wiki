The `Tonik\Gin\Template\Template` class provides a fluent API for working with theme template files.

## Usage

#### Initializing template

```php
use Tonik\Gin\Template\Template;
use Tonik\Gin\Foundation\Config;

$config = new Config([
    'templates' => [
        'extension' => '.tpl.php'
    ],
    'paths' => [
        'directory' => get_template_directory(),
    ],
    'directories' => [
        'templates' => 'resources/templates'
    ]
]);

$template = new Template($config);

$template->setFile('partials/button');
``` 