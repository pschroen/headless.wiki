***

If there's a configuration you'd like to share, or request, feel free to open a pull request to contribute. You can also run Headless in a [Motherless configuration](https://github.com/pschroen/headless/wiki/Motherless-configuration) if WebSocket relaying isn't needed.


### AWS Elastic Beanstalk

Fire-up a Node.js `Single instance` configuration. Single instance is needed because the current Headless implementation works as a WebSocket relay. Below are the `config.js` changes, and `.ebextensions` config file used for [headless.io](https://headless.io/).

```js
exports.http = process.env.PORT;
exports.proxied = true;
```

```yaml
packages: 
  yum:
    git: [] 
commands:
  00-mothership:
    command: iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 36669
option_settings:
  - option_name: NODE_ENV
    value: production
  - namespace: aws:elasticbeanstalk:container:nodejs
    option_name: ProxyServer
    value: none
Resources:
  sslSecurityGroupIngress: 
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupName: {Ref : AWSEBSecurityGroup}
      IpProtocol: tcp
      ToPort: 443
      FromPort: 443
      CidrIp: 0.0.0.0/0
```


### CentOS

Update, install dependencies, and `iptables-services`.

```sh
yum -y update
yum -y groupinstall "Development Tools"
yum -y install iptables-services
```

Build Node.js.

```sh
cd /usr/src
wget http://nodejs.org/dist/v0.10.45/node-v0.10.45.tar.gz
tar xvzf node-v0.10.45.tar.gz
cd node-v0.10.45
./configure
make
make install
node -v
npm -v
```

Install Headless.

```sh
cd /opt
curl -L -s https://github.com/pschroen/headless/archive/stable.tar.gz | tar xvzf -
mv headless-stable headless
cd headless
npm install
```

Upload your Headless configuration, install any additional dependencies, and verify it runs as expected.

```sh
npm start
```

Follow the `systemd` steps below to install Headless as a system service.


### `systemd` for Linux-based systems

```sh
useradd --system headless
mv /opt/headless/headless.service /etc/systemd/system/headless.service
chown -R headless:headless /opt/headless
chmod 755 -R /opt/headless
systemctl daemon-reload
systemctl start headless
systemctl status headless
systemctl enable headless
```

Depending on your configuration you'll want to use `iptables` to redirect your public facing ports.

```sh
vi /etc/sysconfig/iptables
```

```
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3000
COMMIT
```

Enable `iptables-services`, and `reboot`.

```sh
systemctl stop firewalld && systemctl start iptables
systemctl status iptables
firewall-cmd --state
systemctl disable firewalld
systemctl mask firewalld
systemctl enable iptables
reboot
```

Finally verify everything runs as expected.

```sh
systemctl status iptables
systemctl status headless
```

*high fives* :)
