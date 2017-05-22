## Introduction

Separation of visual layer and application logic was always a problem when developing WordPress themes. The starter offers you some additional tools to solve this problem. Ability to share and pass data between divided templates give you a lot of flexibility.

## Configuration

By default template files are stored inside `resources/templates` directory. You can control it inside `config/app.php` file and `directories.templates` property.

```php
'directories' => [
    'templates' => 'resources/templates'
]
```

You may also customize files extension. By default, it is `.tpl.php`, however fell free to change it as you like in configuration file and `templates.extension` option.

```php
'templates' => [
    'extension' => '.tpl.php'
]
```

## Workflow



## Examples

### Rendering theme's single post view with help of hooks

Start with creating a template view for a single post. It is a standard loop with our custom `theme/single/content` action inside. Later, we will hook up to that action and render the content of a post.

```html
<!-- @ resources/templates/single.tpl.php -->

<?php if (have_posts()) : ?>
    <main>
        <?php while (have_posts()) : the_post() ?>
            <?php do_action('theme/single/content') ?>
        <?php endwhile ?>
    </main>
<?php endif ?>
```

Inside the `single.php` controller file, we will simply render a template created above.

```php
// @ single.php

use function App\Theme\template;

template('single');
```

```html
<!-- @ resources/templates/partials/content.tpl.php -->

<article>
    <header>
        <h1><?php the_title() ?></h1>
    </header>

    <p><?php the_content() ?></p>
</article>
```

Now, we can hook to a `theme/single/content` action, which are executed inside `single.tpl.php` file, and render previously created template for post content.

```php
// @ app/Setup/actions.php

function render_post_content()
{
    template('partials/post/content');
}
add_action('theme/single/content', 'App\Theme\Setup\render_post_content');
```