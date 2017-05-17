The `Tonik\Gin\Foundation\Config` class provides a simple way for creating flexible data collections. It implements the `ArrayAccess` interface so you can iterate on it as on standard array.

## Usage

#### Creating config

```php
new Config(['textdomain' => 'theme-textdomain']);
``` 

#### Getting config values

```php
$config = new Config(['textdomain' => 'theme-textdomain']);

$config->get('textdomain');
```

#### Setting config values

```php
$config = new Config(['textdomain' => 'theme-textdomain']);

$config->set('textdomain', 'new-textdomain');
```

#### Checking whether there an entry in config

```php
$config = new Config(['textdomain' => 'theme-textdomain']);

$config->has('textdomain'); // true
$config->has('missing');    // false
```