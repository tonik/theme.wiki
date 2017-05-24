## Introduction

Registering menus allow for creating easily customizable menus areas, which can be managed inside `Appearance > Menus` administration panel.

## Configuration

You should register navigations in `app/Setup/navs.php` file with `register_nav_menus` function.

By default, starter registers the "Primary" navigation. 

```php
register_nav_menus([
    'primary' => __('Primary', config('textdomain')),
]);
```

Add new entries to the array in order to register additional navigations. Assist yourself by using `config()` function to localize menu titles.

```php
register_nav_menus([
    'primary' => __('Primary', config('textdomain')),
    'secondary' => __('Secondary', config('textdomain')),
]);
```

## Usage

Use `wp_nav_menu` to output menu assigned to previously registered navigation area.

```php
wp_nav_menu([
    'theme_location' => 'secondary'
]);
```