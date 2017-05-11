Starter uses placeholder strings for various theme details and information (like name, description and project textdomain), so you can simply find and replace it with your editor. Here a list of all used placeholders with descriptions:

- `{{ theme.name }}` - Theme name.
- `{{ theme.url }}` - URL to the theme.
- `{{ theme.description }}` - Theme short description.
- `{{ theme.version }}` - Theme version number.
- `{{ theme.author }}` - Theme author name.
- `{{ theme.author.url }}` - Website of theme author.
- `{{ theme.textdomain }}` - Theme textdomain string for gettext localization.

## Configuration Files

All of the configuration settings of a theme are stored in the `config/` directory and main `style.css` file. 

#### `style.css`

Standard theme stylesheet file. Defines all displayed details about the theme. Refer to [Codex](https://codex.wordpress.org/Theme_Development#Theme_Stylesheet) for more comprehensive information.

```css
/*
Theme Name: {{ theme.name }}
Theme URI: {{ theme.url }}
Description: {{ theme.description }}
Version: {{ theme.version }}
Author: {{ theme.author }}
Author URI: {{ theme.author.url }}
Text Domain: {{ theme.textdomain }}
License: GPLv2 License
License URI: https://wordpress.org/about/gpl/
*/
```

#### `config/app.php`

Configuration for theme structure paths, files to autoload and other settings of core functionalities. Each option has a short description to let you know about the usage.

> You may easily access these configuration values using the global `config` helper function. Read about this in [Config]() documentation.

#### `config/app.json`

This configuration file is used by theme builder during the build process. Defines a list of front-end assets used by a theme. Also, setups build and development settings.

## Initiating with CLI

Starter comes with simple CLI and `tonik` command, which allows you to easily fill these theme details and information. Simply call `vendor/bin/tonik` command in the theme root directory. A setup wizard will guide you through the entire process.

> Take a note that path to CLI file may be different if you have specified custom `vendor` folder localization in `composer.json` file.

```bash
# Run setup wizard.
$ vendor/bin/tonik
```