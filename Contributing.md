***

Thanks for your interest in contributing to Headless, there are many ways you can contribute and we'll continue to make updates here to help facilitate that.

### Working on Headless with Headless

As Headless contains a built-in debugger and [JSHint](http://jshint.com/) it can be used as an IDE for itself as well, save the following to your user config `users/<user>/config.json` (Ghost config) `"files": []` and a *Headless* button will appear you can use for editing any Headless file.

```json
...
    }, {
        "name": "Headless",
        "path": "."
    }],
...
```

### Forcing restart by quitting

If you're working remotely and modify a Headless file that requires a restart you'll see a *Kill process* button appear beside *Save*.

By default the *Kill process* button will do exactly that, `process.exit()` and if you setup Headless to run continuously with a tool such as [forever](https://www.npmjs.com/package/forever), that will automatically restart the process.

### Restarting with an alternate command

Depending on your configuration you may be running Headless with a start/stop script. You can specify a restart command in `config.js`.

```js
...
// Optional restart command
exports.restart = '/etc/init.d/headless.sh restart';
...
```
