Post types allow you to easily create and manage various content structures. They should be registered inside `app/Structure/posttypes.php` file within `init` action.


```php
namespace App\Theme\Structure;

use function App\Theme\config;

function register_book_post_type()
{
    register_post_type('book', [
        'description' => __('Collection of books.', config('textdomain')),
        'public' => true,
        'supports' => ['title', 'editor', 'excerpt', 'thumbnail'],
    ]);
}
add_action('init', 'App\Theme\Structure\register_book_post_type');
```