## Required tools

Theme uses [NPM](https://www.npmjs.com/) as front-end dependency manager and [Composer](https://getcomposer.org/) as back-end dependency manager. Make sure your development machine have installed following dependencies:

- [Node.js](https://nodejs.org/)
- [NPM](https://www.npmjs.com/)
- [Composer](https://getcomposer.org/)

## Building a Theme

[Webpack](https://webpack.js.org/) is used to compile and optimize theme's scripts, stylesheets and images.

#### Resolving dependences

Before be able to build theme you have to resolve required dependencies.

```bash
# Install composer dependencies.
$ composer install

# Install node dependencies.
$ npm install
```

Now have all the necessary packages to run the build process and start developing your theme.

#### Building a Theme

There are few available commands which help you to build the theme for different environments:

```bash
# Compiles unminified and unoptimized theme assets with source maps.
$ npm run development

# Alias for `development` command.
$ npm run dev

# Compiles minified and optimized theme assets without source maps.
$ npm run production

# Alias for `production` command.
$ npm run prod

# Builds assets for development, runs watcher (recompiles on files change) and BroswerSync (refreshes browser).
$ npm run watch
```

## Environment configuration

### Setting up BroswerSync

```json
"settings": {
    "browserSync": {
        "host": "localhost",
        "port": 3000,
        "proxy": "http://localhost:8080/"
    }
}
```

### Registering project front-end dependencies

```bash
npm install foundation-sites
```

```scss
@import '~foundation-sites/scss/foundation';
```

```js
require('foundation-sites');
```

### Registering project backend-end dependencies

```bash
composer require monolog/monolog
```

## Customizing build process

