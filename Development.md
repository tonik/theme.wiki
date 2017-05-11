## Required tools

Theme uses [NPM](https://www.npmjs.com/) as front-end dependency manager, [Composer](https://getcomposer.org/) as back-end dependency manager and [Webpack](https://webpack.js.org/) to compile and optimize its scripts, stylesheets and images. Make sure your development machine have installed following dependencies:

- [Node.js](https://nodejs.org/) >= 6.0.0
- [NPM](https://www.npmjs.com/)
- [Composer](https://getcomposer.org/)

## Resolving dependences

```bash
# Install composer dependencies.
$ composer install -o

# Install node dependencies.
$ npm install
```

## Available commands

```bash
# Compiles unminified and unoptimized theme assets with source maps.
$ npm run development

# Alias for `development` command.
$ npm run dev

# Compiles minified and optimized theme assets without source maps.
$ npm run production

# Alias for `production` command.
$ npm run prod

# Builds assets for development, runs watcher and BroswerSync.
$ npm run watch
```

## Environment configuration

### Setting up BroswerSync

### Registering project front-end dependences

### Registering project backend-end dependences