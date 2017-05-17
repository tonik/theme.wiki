The `Tonik\Gin\Asset\Asset` class provides simple API for retrieving information and details about theme asset files. You can easily pull they URLs, directory paths or check if actually exist.

## Usage

#### Initializing asset

```php
use Tonik\Gin\Asset\Asset;
use Tonik\Gin\Foundation\Config;

$config = new Config([
    'paths' => [
        'directory' => get_template_directory(),
        'uri' => get_template_directory_uri(),
    ],
    'directories' => [
        'assets' => 'resources/assets',
        'public' => 'public',
    ]
]);

$asset = new Asset($config);
``` 

```php
$asset->setFile('js/app.js');
```

#### Getting asset relative path

```php
$asset->getRelativePath();

// 'public/js/app.js'
```

#### Getting asset URI

```php
$asset->getUri();

// 'http://website.com/wp-content/themes/<theme-name>/public/js/app.js'
```

#### Getting asset path

```php
$asset->getPath();

// 'website/directory/wp-content/themes/<theme-name>/public/js/app.js'
```

#### Checking if asset file exist

```php
$asset->fileExists();

// true or false
```