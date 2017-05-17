The `Tonik\Gin\Foundation\Config` class provides a simple way for creating flexible data collections. It implements the `ArrayAccess` interface so you can iterate on it as on standard array.

> It's recommended to use [`config()`](//github.com/tonik/tonik/wiki/Helper-functions) helper function for accessing theme configuration.

## Usage

#### Creating config

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

// $config: class Tonik\Gin\Foundation\Config()
``` 

#### Getting all configuration values

```php
$config->all();
(array) $config;

// ['textdomain' => 'theme-textdomain']
```

#### Getting single configuration values

```php
$config->get('textdomain');
$config['textdomain'];

// 'theme-textdomain'
```

#### Setting single configuration values

```php
$config->set('textdomain', 'new-textdomain');
$config['textdomain'] = 'new-textdomain';

// ['textdomain' => 'new-textdomain']
```

#### Checking whether there an entry in configuration

```php
$config->has('textdomain');   // true
$config->has('missing');      // false

isset($config['textdomain']); // true
isset($config['missing']);    // false
```