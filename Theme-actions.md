Actions allow you to trigger various logic at the specific moments or places when executing your application. They should be registered inside `app/Setup/actions.php` file.

As a simple example, let's output `Hello World` to the footer.

```php
namespace App\Theme\Setup;

function render_hello_text()
{
    echo "Hello world!";
}
add_action('wp_footer', 'App\Theme\Setup\render_hello_text');
```

## Examples

### Rendering template partials with actions

```html
<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post() ?>
        <?php do_action('theme/single/content') ?>
    <?php endwhile ?>
<?php endif ?>
```

```html

<article>
    <header>
        <h1><?php the_title() ?></h1>
    </header>

    <p><?php the_content() ?></p>
</article>
```

```php
function render_post_content()
{
    template(['partials/post/content', get_post_format()]);
}
add_action('theme/single/content', 'App\Theme\Setup\render_post_content');
```