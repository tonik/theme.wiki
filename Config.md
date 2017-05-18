The `Tonik\Gin\Foundation\Config` class provides a simple way for creating flexible data collections. It implements the `ArrayAccess` interface so you can also iterate on it as on standard array.

## Usage

#### Initializing config

Pass an array of configuration options on class initialization. 

```php
use Tonik\Gin\Foundation\Config;

$config = new Config(['textdomain' => 'theme-textdomain']);

// $config: class Tonik\Gin\Foundation\Config()
``` 

#### Getting all configuration values as an array

If you want to get a standard array with your configuration options, call `all` method or directly cast config variable to an array.

```php
$config->all();
(array) $config;

// ['textdomain' => 'theme-textdomain']
```

#### Getting single configuration values

You can get a single configuration value with `get` method and option name as the argument.

```php
$config->get('textdomain');
$config['textdomain'];

// 'theme-textdomain'
```

#### Setting single configuration values

You may also set configuration options after creating. Run `set` method with the option name to update as a first argument and new value as second.

```php
$config->set('textdomain', 'new-textdomain');
$config['textdomain'] = 'new-textdomain';

// ['textdomain' => 'new-textdomain']
```

#### Checking whether there an entry in configuration

The `has` method verifies if an option exists in the configuration.

```php
$config->has('textdomain');   // true
$config->has('missing');      // false

isset($config['textdomain']); // true
isset($config['missing']);    // false
```