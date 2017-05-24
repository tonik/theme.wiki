## Configuration

The sidebars are areas (managed in `Appearance > Widgets`) where you may allocate customizable widgets and display it at the specified place. You should register your sidebars inside `app/Setup/sidebars.php` file with `register_sidebar` function within `widgets_init` action hook.

Inside `sidebars.php` you will see an example sidebar. Customize it to your needs or add another one.

```php
register_sidebar([
    'id' => 'sidebar',
    'name' => __('Sidebar', config('textdomain')),
    'description' => __('Website sidebar', config('textdomain')),
]);
```

## Usage

To render sidebar content just run `dynamic_sidebar` function with a previously registered sidebar name.

```php
<?php dynamic_sidebar('sidebar') ?>
```