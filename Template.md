The `Tonik\Gin\Template\Template` class provides a fluent API for working with theme template files.

## Usage

### Initializing template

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

$template->setFile('button');
``` 

### Getting template relative path

```php
$template->getRelativePath();

// 'resources/templates/button.tpl.php'
```

### Getting template directory path

```php
$template->getPath();

// 'website/directory/resources/templates/button.tpl.php'
```

### Rendering template

```html
<!-- @ resources/templates/button.tpl.php -->
<button>Click me!</button>
```
```php
$template->render();
```

```html
<!-- @ resources/templates/button.tpl.php -->
<button><?= $title =></button>
```
```php
$template->render(['title' => 'Click me']);
```