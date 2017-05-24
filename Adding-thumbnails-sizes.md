## Introduction

Registering own thumbnails allows for creating additional images sizes, beyond those shipped with WordPress.

## Configuration

Your new image sizes should be registered inside `app/Setup/thumbnails.php` file with `add_image_size` function within `after_setup_theme` action hook.

```php
add_image_size('custom-thumbnail', 800, 600, true);
```

## Usage

Reference name of newly created image size when outputting images.

```php
<?php the_post_thumbnail('custom-thumbnail'); ?>
```