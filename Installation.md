## Creating New Theme

Create project via `composer create-project` composer command.

```bash
$ composer create-project tonik/tonik <theme-name>
```

You can also directly download or clone the repository to the `wp-content/themes` directory.

```bash
# Clone repository to the <theme-name> folder.
$ git clone git@github.com:tonik/tonik.git <theme-name>
```

## Resolving Theme Dependences

Install back-end dependencies and generate an autoloading file.

```bash
# Install composer dependencies.
$ composer install -o
```

Install front-end dependencies and builder.

```bash
# Install node dependencies.
$ npm install
```

## Compiling Theme Assets

Starter registers and enqueues theme's main stylesheet by default. We need to compile it before moving on.

> More detailed documentation about managing and building theme assets you will find in [Development]() documentation.

```bash
# Compile theme front-end assets.
$ npm run dev
```

## Activate Theme

Now, you are ready to bootstrap your newly created theme. Go to the WordPress admin panel and activate the theme on `Appearance > Themes` page. Familiar with WP-CLI? Use `theme activate` command.

```bash
# Activate newly created theme.
$ wp theme activate <theme-name>
```
