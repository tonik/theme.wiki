Here a list of all used placeholders with descriptions:

- `{{ theme.name }}` - Theme name.
- `{{ theme.url }}` - URL to the theme.
- `{{ theme.description }}` - Theme short description.
- `{{ theme.version }}` - Theme version number.
- `{{ theme.author }}` - Theme author name.
- `{{ theme.author.url }}` - Website of theme author.
- `{{ theme.textdomain }}` - Theme textdomain string for gettext localization.
- `App\Theme` - Theme main namespace.

## Filling Theme Details

Starter uses placeholder strings for various theme details and information (like name, description and project textdomain), so you can simply find and replace it with your editor. However, it is faster to use our CLI to do it for us.

Starter comes with simple CLI and `tonik` command, which allows you to easily fill these theme details and information. Simply call `vendor/bin/tonik` command in the theme root directory. A setup wizard will guide you through the entire process.

> Take a note that path to CLI file may be different if you have specified custom `vendor` folder localization in `composer.json` file.

```bash
# Run setup wizard.
$ vendor/bin/tonik
```