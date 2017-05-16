

#### `theme()`

> More details about using theme service container in [Service Container documentation]().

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

#### `asset_path()`