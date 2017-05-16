Starter provides a variety of global "helper" functions. They facilitate the use of starter foundation modules and functionalities. You can reach for them at any moment inside your theme components.

All helpers should be stored in `app/helpers.php` file. Feel free to define your own functions in here.

#### `theme()`

Helper function for accessing global Theme Service Container. Read more about usage in [Service Container]() documentation.

```php
use function App\Theme\theme;

$theme = theme();

// $theme: class Tonik\Gin\Foundation\Theme()
```

```php
use function App\Theme\theme;

$config = theme()->get('config');
$config = theme('config');

// $config: class Tonik\Gin\Config()
```

#### `config()`

```php
use function App\Theme\config;

$config = config();

// $config: ['textdomain' => 'textdomain-slug']
```

```php
use function App\Theme\config;

$textdomain = config()->get('textdomain');
$textdomain = config('textdomain');
$textdomain = config()['textdomain'];

// $textdomain: 'textdomain-slug'
```

#### `template()`

```html
<!-- @ resources/templates/partials/button.tpl.php -->
<button><?= $title ?></button>
```
```php
use function App\Theme\template;

template('partials/button', ['title' => 'Click me']);

// Outputs: <button>Click me</button>
```

```html
<!-- @ resources/templates/partials/button-input.tpl.php -->
<input type="submit" value="<?= $title ?>">
```
```php
use function App\Theme\template;

template(['partials/button', 'input'], ['title' => 'Click me'])

// Outputs: <input type="submit" value="Click me">
```

#### `asset()`

```php
use function App\Theme\asset;

$asset = asset('css/app.css');

// $asset: class Tonik\Gin\Asset()
```

#### `asset_path()`

```php
use function App\Theme\asset;

$path = asset_path('css/app.css');

// $path: '//localhost:3000/public/css/app.css'
```