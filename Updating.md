***

There are three locations where configurations are stored, `config.js`, `shell/config.json` and the `users` directory which contains your user files.

### Updating an install with default configurations

Just overwrite the contents of your install with all the files from the repository, making sure your `users` directory remains intact.

```sh
curl -O -L https://github.com/pschroen/headless/archive/stable.zip
unzip -o stable.zip
cd headless-stable
npm start
```

### Updating an install without clobbering configurations

If you've modified `config.js` or `shell/config.json` then the process for updating is the same except we'll ignore these two when extracting the archive.

```sh
curl -O -L https://github.com/pschroen/headless/archive/stable.zip
unzip -o stable.zip -x *config.js *shell/config.json
cd headless-stable
npm start
```
