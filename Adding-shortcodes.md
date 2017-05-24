## Configuration

Shortcodes allow you to easily embed a dynamic content into the body of a page or post in the form of a simple string. 

## Usage

```
function render_shortcode($atts, $content)
{
    // logic
}
add_shortcode('button', 'App\Theme\Setup\render_shortcode');
```

## Examples

### Rendering button with `template()` helper function

```php
function render_button_shortcode($atts, $content)
{
    $attributes = shortcode_atts([
        'href' => '#'
    ], $atts);

    ob_start();

    template('shortcodes/button', compact('attributes', 'content'));

    return ob_get_clean();
}
add_shortcode('button', 'App\Theme\Setup\render_button_shortcode');
```