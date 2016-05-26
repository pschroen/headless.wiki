***

There are three locations where configurations are stored, `config.js`, `shell/config.json` and the `users` directory which contains your user files.

### Updating with default configurations

Just overwrite the contents of your install with all the files from the repository, making sure your `users` directory remains intact.

```sh
cd headless-stable
curl -sL https://github.com/pschroen/headless/archive/stable.tar.gz | tar -zx --strip=1 --overwrite
npm install
npm start
```

### Updating without clobbering configurations

If you've modified `config.js` or `shell/config.json` then the process for updating is the same except we'll ignore these two when extracting the archive.

```sh
cd headless-stable
curl -sL https://github.com/pschroen/headless/archive/stable.tar.gz | tar -zx --strip=1 --overwrite --exclude='config.js' --exclude='shell/config.json'
npm install
npm start
```

### Updating the `shell`

If you've installed a *Shell* through a *List* then the files will have been checked-out from the [Shell scripts](https://github.com/pschroen/shell) repository with `git` and can be updated as well.

```sh
cd headless-stable/shell
git pull origin stable
```

### Updating automatically

If you're using a start/stop script or starting on boot you can check if a newer stable version is available. The following technique is used for both the [QPKG](https://github.com/pschroen/headless/tree/qpkg) and [[PiHead]] releases.

```sh
cd headless-stable
UPGRADE=$(curl -sLk https://github.com/pschroen/headless/raw/stable/package.json|\
    node -pe "\
    parseInt(JSON.parse(require('fs').readFileSync('/dev/stdin').toString()).version.replace(/\./g,''),10)>\
    parseInt(JSON.parse(require('fs').readFileSync('package.json').toString()).version.replace(/\./g,''),10)\
    ")
if [ "$UPGRADE" = "true" ]; then
    echo "Upgrading to latest stable..."
    curl -sLk https://github.com/pschroen/headless/archive/stable.tar.gz | tar -zx --strip=1 --overwrite --exclude='config.js' --exclude='shell/config.json'
    npm install
    if [ -x shell/.git ]; then
        cd shell
        git pull origin stable
        cd ..
    fi
    VERSION=$(node -pe "JSON.parse(require('fs').readFileSync('package.json').toString()).version")
    echo "Upgrade to version $VERSION complete"
fi
```
