The `Tonik\Gin\Foundation\Theme` class is a backbone of the theme and fulfills the services container role. Utilizes a [singleton pattern](//en.wikipedia.org/wiki/Singleton_pattern), so every time you initiate it you will receive the same object.

## Usage

### Initializing theme container

```php
use Tonik\Gin\Foundation\Theme;

$theme = new Theme();
``` 