## Installation

### Creating new Theme

Create project via `composer create-project` composer command.

```bash
$ composer create-project tonik/tonik <theme-name>
```

You can also directly download or clone the repository to the `wp-content/themes` directory.

```bash
# Clone repository to the <theme-name> folder.
$ git clone git@github.com:tonik/tonik.git <theme-name>
```

### Resolving Dependences

Install back-end dependencies and generate an autoloading file.

```bash
# Install composer dependencies.
$ composer install -o
```

Install frontend dependencies and task runner.

```bash
# Install node dependencies.
$ npm install
```
