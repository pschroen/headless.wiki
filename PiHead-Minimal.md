***

The minimal version is based on [darkbasic](http://www.linuxsystems.it/author/darkbasic/)'s [minimal image](http://www.linuxsystems.it/raspbian-wheezy-armhf-raspberry-pi-minimal-image/), and is the version released as the official [PiHead image](https://headless.io/) binary download.


## Installation

The steps below are mostly the same as the [[PiHead]] steps, with some additional steps to make it more like a normal Raspbian image (but with all the [benefits](http://www.linuxsystems.it/raspbian-wheezy-armhf-raspberry-pi-minimal-image/) of using [darkbasic](http://www.linuxsystems.it/author/darkbasic/)'s version). Download the [minimal image](http://www.linuxsystems.it/raspbian-wheezy-armhf-raspberry-pi-minimal-image/), and write the image to your SD card.

*For OS X, note the RAW disk device `rdisk` is much quicker.*

```sh
sudo dd bs=1m if=path_of_your_image.img of=/dev/rdisk<n>
```

SSH into the RPi as **`root`**. The **root password** is `raspberry`. Remove the `Linux Swap` partition and reboot.

```sh
sed -i "/\/dev\/mmcblk0p3/d" /etc/fstab
fdisk /dev/mmcblk0 <<EOF
p
d
3
p
w
EOF
reboot
```

Log back into the RPi, set `hostname` and your `i18n` locale.

```sh
export HOSTNAME=raspberrypi
echo $HOSTNAME > /etc/hostname
echo -e "127.0.1.1\t$HOSTNAME" >> /etc/hosts
export LANG=en_CA.UTF-8
sed -i "s/^it_IT.UTF-8 UTF-8/# it_IT.UTF-8 UTF-8/" /etc/locale.gen
sed -i "s/^# $LANG UTF-8/$LANG UTF-8/" /etc/locale.gen
locale-gen
echo LANG=$LANG > /etc/default/locale
update-locale
```

Update, upgrade, install dependencies, and [raspi-config](https://github.com/asb/raspi-config).

```sh
echo "deb http://archive.raspberrypi.org/debian/ wheezy main" >> /etc/apt/sources.list
wget http://archive.raspberrypi.org/debian/raspberrypi.gpg.key
apt-key add raspberrypi.gpg.key
rm raspberrypi.gpg.key
apt-get update
apt-get -y upgrade
apt-get -y install sudo python build-essential fontconfig raspi-config keyboard-configuration git-core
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

Cleanup. Add `pi` user, clear history, change to the `pi` user, and disable `root` login.

```sh
apt-get clean
apt-get -y autoremove
adduser pi --disabled-password --gecos ""
echo "pi:raspberry"|chpasswd
usermod -G pi,adm,dialout,cdrom,sudo,audio,video,plugdev,games,users,netdev pi
dmesg -C && cat /dev/null > ~/.bash_history && history -c && su pi
sudo passwd -l root
```

Install Headless.

```sh
cd /home/pi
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
# Give the network interface some time to obtain an IP address
echo "\nWaiting 20 seconds for IP address..."
sleep 20

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

# Headless
if [ "$_IP" ]; then
  echo "\nStarting Headless..."
  _TZ=$(/usr/bin/curl -s -L -k https://headless.io/timezone) || true
  printf "Setting Time Zone to %s\n" "$_TZ"
  echo "$_TZ" > /etc/timezone
  /usr/sbin/dpkg-reconfigure -f noninteractive tzdata
  cd /home/pi/headless-stable
  _UPGRADE=$(/usr/bin/curl -s -L -k https://github.com/pschroen/headless/raw/stable/package.json|\
    /usr/bin/node -pe "\
    parseInt(JSON.parse(require('fs').readFileSync('/dev/stdin').toString()).version.replace(/\./g,''),10)>\
    parseInt(JSON.parse(require('fs').readFileSync('package.json').toString()).version.replace(/\./g,''),10)\
    ")
  if [ "$_UPGRADE" = "true" ]; then
    echo "Upgrading to latest stable..."
    /usr/bin/curl -s -O -L -k https://github.com/pschroen/headless/archive/stable.tar.gz
    tar xzf stable.tar.gz --overwrite --strip=1 --exclude='config.js' --exclude='shell/config.json'
    rm stable.tar.gz
    npm install
    _VERSION=$(/usr/bin/node -pe "JSON.parse(require('fs').readFileSync('package.json').toString()).version")
    echo "Upgrade to version $_VERSION complete"
  fi
  su - pi -c "cd /home/pi/headless-stable && forever start headless.js"
fi
```

Cleanup. Clear history, shutdown and power off.

```sh
cd ..
rm -r tmp
sudo rm /etc/udev/rules.d/70-persistent-net.rules
cat /dev/null > ~/.bash_history && history -c && sudo shutdown now && exit
```

Clone the disk, compress and release.

```sh
sudo fdisk -l /dev/sdb
sudo dd bs=512 if=/dev/sdb count=<end block+1> of=`date +%Y-%m-%d`-wheezy-raspbian-pihead.img
zip -9 pihead_latest.zip `date +%Y-%m-%d`-wheezy-raspbian-pihead.img
```
