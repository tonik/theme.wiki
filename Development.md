
## Development

### Initializing a Theme

Starter comes with simple CLI and `tonik` command, which allows you to easily fill theme details and information like name, description and project namespace. Simply call `vendor/bin/tonik` command in the theme root directory. A setup wizard will guide you through the entire process.

```bash
# Run setup wizard.
$ vendor/bin/tonik
```

### Building a Theme

Theme uses [Webpack](https://webpack.js.org/) to compile and optimize its scripts, stylesheets and assets.

```bash
# Build theme for development.
$ npm run dev

# Build theme for production.
$ npm run prod

# Watch for file changes, rebuild theme and refresh the browser.
$ npm run watch
```