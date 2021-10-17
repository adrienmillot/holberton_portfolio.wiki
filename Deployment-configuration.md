[[Home]]

# Server side

## Puppet installation

```
sudo apt install puppet-master
```

## Puppet configuration

```
# /etc/puppet/puppet.conf
[main]

logdir=/var/log/puppet
vardir=/var/lib/puppet
ssldir=/var/lib/puppet/ssl
rundir=/var/run/puppet
factpath=$vardir/lib/facter
templatedir=$confdir/templates

[master]

report=true
reports=log,store
modulepath=/etc/puppet/modules
```

# Client side

## Agent installation

```bash
sudo apt install puppet
```

## Firewall rules

``̀`
sudo ufw allow proto tcp from <CLIENT_IP> port 8140
```

## Certificate asking

```bash
puppet agent --waitforcert 60 --test 
```