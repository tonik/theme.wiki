```bash
git clone <repo-url> <directory-name>
```

```bash
# Install composer dependencies.
$ composer install -o --no-dev

# Install node dependencies.
$ npm install
```

All files inside `public/` directory are ignored, it's recommended to not store compiled assets inside the repository, because of that we have to recompile theme after each deploy.

```bash
# Build a theme.
$ npm run production
```

After building we can clean up the `node_modules/`

```bash
# Remove node_modules folder.
$ rm -rf node_modules/
```