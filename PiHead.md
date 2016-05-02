***

Below you'll find steps to build a PiHead image based on the Minimal image [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/). Many of these steps are useful for other platforms and devices as well. :)


## Installation

Download the [Raspbian Jessie Lite image](https://www.raspberrypi.org/downloads/raspbian/), and write the image to your SD card.

*For OS X, note the RAW disk device `rdisk` is much quicker.*

```sh
sudo dd bs=1m if=path_of_your_image.img of=/dev/rdisk<n>
```

SSH into the RPi as `pi` and change to `root`. Set your `i18n` locale, US keyboard, update, upgrade, install dependencies, and [rpi-update](https://github.com/Hexxeh/rpi-update).

```sh
sudo su
export LANG=en_CA.UTF-8
sed -i "s/^en_GB.UTF-8 UTF-8/# en_GB.UTF-8 UTF-8/" /etc/locale.gen
sed -i "s/^# $LANG UTF-8/$LANG UTF-8/" /etc/locale.gen
locale-gen
echo LANG=$LANG > /etc/default/locale
update-locale
sed -i "s/^XKBLAYOUT=\"gb\"/XKBLAYOUT=\"us\"/" /etc/default/keyboard
apt-get update
apt-get -y upgrade
apt-get -y install fontconfig rpi-update
```

Install Node.js.

```sh
wget http://nodejs.org/dist/v0.10.28/node-v0.10.28-linux-arm-pi.tar.gz
tar xvzf node-v0.10.28-linux-arm-pi.tar.gz
mkdir -p /opt/node
mv node-v0.10.28-linux-arm-pi/* /opt/node
rm -r node-v0.10.28-linux-arm-pi*
ln -s /opt/node/bin/node /usr/bin/node
ln -s /opt/node/bin/npm /usr/bin/npm
which node
which npm
node -v
npm -v
```

Install PhantomJS.

```sh
mkdir -p /opt/phantomjs/bin
wget https://github.com/piksel/phantomjs-raspberrypi/raw/master/bin/phantomjs -P /opt/phantomjs/bin/
chmod +x /opt/phantomjs/bin/phantomjs
ln -s /opt/phantomjs/bin/phantomjs /usr/bin/phantomjs
which phantomjs
phantomjs -v
```

Cleanup. Clear history, exit `root` and drop back to the `pi` user.

```sh
apt-get clean
apt-get -y autoremove
dmesg -C && cat /dev/null > ~/.bash_history && history -c && exit
```

Install Headless.

```sh
wget https://github.com/pschroen/headless/archive/stable.tar.gz
tar xvzf stable.tar.gz
rm stable.tar.gz
cd headless-stable
sed -i "s/^\/\/exports.phantomjs = 'bin\/phantomjs';/exports.phantomjs = '\/usr\/bin\/phantomjs';/" config.js
sed -i "/\"phantomjs\":/d" package.json
npm install
sudo npm -g install forever
```

On boot automatically set Time Zone, upgrade Headless if a newer stable version is available and run Headless forever. Add the following to `/etc/rc.local` before the final `exit 0`.

```sh
sudo nano /etc/rc.local
```

```sh
# Headless
echo "\nStarting Headless..."
_TZ=$(curl -s -L -k https://headless.io/timezone) || true
printf "Setting Time Zone to %s\n" "$_TZ"
echo "$_TZ" > /etc/timezone
dpkg-reconfigure -f noninteractive tzdata
cd /home/pi/headless-stable
_UPGRADE=$(curl -s -L -k https://github.com/pschroen/headless/raw/stable/package.json|\
  node -pe "\
  parseInt(JSON.parse(require('fs').readFileSync('/dev/stdin').toString()).version.replace(/\./g,''),10)>\
  parseInt(JSON.parse(require('fs').readFileSync('package.json').toString()).version.replace(/\./g,''),10)\
  ")
if [ "$_UPGRADE" = "true" ]; then
  echo "Upgrading to latest stable..."
  curl -s -O -L -k https://github.com/pschroen/headless/archive/stable.tar.gz
  tar xzf stable.tar.gz --overwrite --strip=1 --exclude='config.js' --exclude='shell/config.json'
  rm stable.tar.gz
  npm install
  _VERSION=$(node -pe "JSON.parse(require('fs').readFileSync('package.json').toString()).version")
  echo "Upgrade to version $_VERSION complete"
fi
su - pi -c "cd /home/pi/headless-stable && forever start headless.js"
```

List the partition tables, make note of the last `End` block.

```sh
sudo fdisk -l
```

Cleanup. Clear history, shutdown and power off.

```sh
cd ..
rm -r tmp
sudo rm /lib/udev/rules.d/75-persistent-net-generator.rules
cat /dev/null > ~/.bash_history && history -c && sudo shutdown now && exit
```

Clone the disk with the last `End` block plus one (+1), compress and release.

```sh
sudo dd bs=512 if=/dev/rdisk<n> count=<end block+1> of=`date +%Y-%m-%d`-raspbian-jessie-pihead.img
zip -9 pihead_latest.zip `date +%Y-%m-%d`-raspbian-jessie-pihead.img
```
