***

[https://headless.io/timezone](https://headless.io/timezone)

Returns the IANA Time Zone in `text/plain` of the remote connection's IP address. This script requires version **0.0.2** of the [maxmind-db-reader](https://www.npmjs.com/package/maxmind-db-reader) module.

```sh
curl -O -L http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz
gunzip GeoLite2-City.mmdb.gz
mkdir mmdb
mv GeoLite2-City.mmdb mmdb/
npm install maxmind-db-reader@0.0.2
npm start
```

Note this script will only return a result for a WAN IP address. If you're running the script from your LAN, or the time zone for the IP address cannot be found it will return `Etc/UTC`.

```js
/**
 * Headless Geo Timezone.
 *
 * @author   Patrick Schroen / https://github.com/pschroen
 * @license  MIT Licensed
 */

/* jshint strict:true, eqeqeq:true, newcap:false, multistr:true, expr:true, loopfunc:true, shadow:true, node:true, phantom:true, indent:4 */
/* globals shell */
"use strict";

var utils = require(shell.path+'/modules/utils'),
    Script = utils.Script(module.id, "Geo Timezone");

// http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz
var mmdbreader = require('maxmind-db-reader');

/**
 * Initialize.
 *
 * @param    {Probe} probe Instance
 * @param    {undefined|Object} [load] Payload
 * @param    {undefined|initCallback} [callback]
 */
function init(probe, load, callback) {
    probe.log("["+exports.id+"] Loading "+exports.name+" and searching for "+load.remoteAddress);
    var cities = new mmdbreader(shell.path+'/mmdb/GeoLite2-City.mmdb'),
        geodata = cities.getGeoData(load.remoteAddress);
    probe.log("["+exports.id+"] Geo data: "+JSON.stringify(geodata));
    callback(geodata && geodata.location.time_zone ? geodata.location.time_zone : 'Etc/UTC', 'text/plain');
}
Script.prototype.init = init;

module.exports = exports = new Script();
```

This product includes GeoLite2 data created by MaxMind, available from
<a href="http://www.maxmind.com">http://www.maxmind.com</a>.
