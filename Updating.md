***

There are three locations where configurations are stored, `config.js`, `shell/config.json` and the `users` directory which contains your user files.

### Updating an install with default configurations

Just overwrite the contents of your install with all the files from the repository, making sure your `users` directory remains intact.

```sh
curl -O -L https://github.com/pschroen/headless/archive/stable.zip
unzip -o stable.zip
rm stable.zip
cd headless-stable
npm install
npm start
```

### Updating an install without clobbering configurations

If you've modified `config.js` or `shell/config.json` then the process for updating is the same except we'll ignore these two when extracting the archive.

```sh
curl -O -L https://github.com/pschroen/headless/archive/stable.zip
unzip -o stable.zip -x *config.js *shell/config.json
rm stable.zip
cd headless-stable
npm install
npm start
```


### Updating automatically

If you're using a start/stop script or starting on boot you can check if a newer stable version is available. The following technique is used for both the [QPKG](https://github.com/pschroen/headless/tree/qpkg) and [[PiHead]] releases.

```sh
UPGRADE=$(curl -s -L -k https://github.com/pschroen/headless/raw/stable/package.json|\
    node -pe "\
    parseInt(JSON.parse(require('fs').readFileSync('/dev/stdin').toString()).version.replace(/\./g,''),10)>\
    parseInt(JSON.parse(require('fs').readFileSync('package.json').toString()).version.replace(/\./g,''),10)\
    ")
if [ "$UPGRADE" = "true" ]; then
    echo "Upgrading to latest stable..."
    curl -s -O -L -k https://github.com/pschroen/headless/archive/stable.tar.gz
    tar xzf stable.tar.gz --overwrite --strip=1 --exclude='config.js' --exclude='shell/config.json'
    rm stable.tar.gz
    npm install
    VERSION=$(node -pe "JSON.parse(require('fs').readFileSync('package.json').toString()).version")
    echo "Upgrade to version $VERSION complete"
fi
```
