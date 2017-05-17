The `Tonik\Gin\Foundation\Config` class provides a simple way for creating flexible data collections. It implements the `ArrayAccess` interface so you can iterate on it as on standard array.

## Usage

#### Creating config

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

// $config: class Tonik\Gin\Foundation\Config(['textdomain' => 'theme-textdomain'])
``` 

#### Getting all configuration values

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

$config->all();

// ['textdomain' => 'theme-textdomain']
```

#### Getting single configuration values

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

$config->get('textdomain');

// 'theme-textdomain'
```

#### Setting single configuration values

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

$config->set('textdomain', 'new-textdomain');

// ['textdomain' => 'new-textdomain']
```

#### Checking whether there an entry in configuration

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

$config->has('textdomain'); // true
$config->has('missing');    // false
```