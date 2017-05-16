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

# Builds assets for development, runs watcher (recompiles on change) 
# and BroswerSync (refreshes browser).
$ npm run watch
```

## Handling project dependencies

### Front-end dependencies

All of the front-end packages necessary for your theme can be found in the `package.json`. Of course, you can specify and install other packages required by your project with [`npm install`](https://docs.npmjs.com/cli/install) command or by adding additional fields to the `package.json` file.

```bash
npm install foundation-sites
```

Builder helps you also with importing third-parity stylesheet libraries. Instead of referring path directly to the `node_modules/` directory, simply include it with `~` at the beginning. Builder will take care of it for you.

```scss
@import '~foundation-sites/scss/foundation';
```

Thanks to Babel you can use all of [ES6](https://babeljs.io/learn-es2015/) goodness. Especially, importing external scripts as modules.

```js
// CommonJS
require('foundation-sites')

// ES6 Modules
import $ from 'jquery'
```

### Backend-end dependencies

The starter is configured to pull in Composer’s autoload file. All you need to do is require the desired package.

```bash
composer require monolog/monolog
```

Afterward, it will be available inside every component of the project. Just import package namespaces and use it.

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
```

## Environment configuration

### Setting up BroswerSync

[BroswerSync](https://browsersync.io/) can monitor your files for changes and automatically refresh browser for you.

Configure its settings in `config/app.json` file and start Webpack's development server using the `npm run watch` command. Now, after every file modification, your changes will be instantly reflected in the browser.
 
```json
"settings": {
    "browserSync": {
        "host": "localhost",
        "port": 3000,
        "proxy": "http://localhost:8080/"
    }
}
```

For example, if you are using [Wocker](https://wckr.github.io/), simply pass `wocker.dev` domain as the proxy field value. After you should be able to visit your WordPress installation at http://localhost:3000/ address.

```json
"settings": {
    "browserSync": {
        "host": "localhost",
        "port": 3000,
        "proxy": "http://wocker.dev/"
    }
}
```

## Customizing build process

Builder rules and procedures are stored in the `build/` directory. There is a standard `webpack.config.js` and `app.config.js` which contains builder default settings. These settings are extended with theme's `config/app.json` configuration file where you can easily overwrite these defaults.

### Adding new asset entries

Inside your theme's `config/app.js` you will find `assets` property. It holds a list of file paths which will be processed by the builder and outputted to the `public` directory.

As you can see, by default, we already building main stylesheets and scripts of theme and framework.

```json
"assets": {
  "app": [
    "./resources/assets/js/app.js",
    "./resources/assets/sass/app.scss"
  ],

  "foundation": [
    "./resources/assets/js/foundation.js",
    "./resources/assets/sass/foundation.scss"
  ]
}
```

Let's assume you need to add additional script. It will be loaded separately, only on the specific page. Of course, you have to start with creating an actual file in the `resources/assets/js` folder.

### Customizing asset output paths and filenames

### Additional features settings

### Giving access to the global variables inside theme's scripts 