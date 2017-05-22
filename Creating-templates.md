## Introduction

## Configuration

By default template files are stored inside `resources/templates` directory. You can control it inside `config/app.php` file and `directories.templates` property.

```php
'directories' => [
    'templates' => 'resources/templates'
]
```

You may also customize files extension. By default, it is `.tpl.php` however fell free to change it as you like in configuration file and `templates.extension` option.

```php
'templates' => [
    'extension' => '.tpl.php'
]
```

## Usage

## Example