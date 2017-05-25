Actions allow you to trigger various logic at the specific moments or places when executing your application. They should be registered inside `app/Setup/actions.php` file.

As a simple example, let's output `Hello World` to the footer.

```php
namespace App\Theme\Setup;

function render_text()
{
    echo "Hello world!";
}
add_action('wp_footer', 'App\Theme\Setup\render_text');
```

## Examples

### Rendering template partials with actions

Start with making `single.tpl.php` post template with standard WordPress loop, but instead of the actual post body, let's create custom `theme/single/content` action. You will later hook to that action to render actual post content.

```html
<!-- @ resources/templates/single.tpl.php -->

<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post() ?>
        <?php do_action('theme/single/content') ?>
    <?php endwhile ?>
<?php endif ?>
```

Next, create the `content.tpl.php` template with a content of the post.

```html
<!-- @ resources/templates/partials/single/content.tpl.php -->

<article>
    <header>
        <h1><?php the_title() ?></h1>
    </header>

    <p><?php the_content() ?></p>
</article>
```

Now, hook to previously created action inside `single.tpl.php` and render `content.tpl.php` file with `template()` function. Notice the use of `get_post_format()` to output a diffrent template variant based on the post format.

```php
// @ app/Setup/actions.php

function render_post_content()
{
    template(['partials/post/content', get_post_format()]);
}
add_action('theme/single/content', 'App\Theme\Setup\render_post_content');
```