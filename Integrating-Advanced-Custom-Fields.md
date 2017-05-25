[Advanced Custom Fields](https://www.advancedcustomfields.com/) initiation files may be easily blended into a current folder structure. It's recommended to create additional `ACF/` directory inside `Structure/` folder. You can hold there all components related to ACF (like creating fields schema and custom admin pages).

```
theme
    ├── app/
    │   ├── Structure/
    │   │   ├── ACF/                # — Directory for ACF components
    │   │   │   ├── settings.php    # — Theme settings page configuration file
```

For example, let's make administration page for theme's general settings.

```php
namespace App\Theme\Structure\ACF;

use function App\Theme\config;

if(function_exists('acf_add_options_page')) {
    acf_add_options_page([
        'page_title' => __('Theme Settings', config('textdomain')),
        'menu_title' => __('Theme Settings', config('textdomain')),
        'menu_slug' => 'theme-settings',
        'capability' => 'edit_posts',
        'redirect' => false
    ]);
}
```

Finally, add the component file to autoload list inside the configuration file.

```php
'autoload' => [
    //...
    'Structure/ACF/settings.php',
    //...
],
```