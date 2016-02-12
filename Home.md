# Welcome to the *DevOps* wiki!

Modules short description and relationship. 

All information about the modules are described on reference.

| Module | Description | Dependencies |
|:-:|:-:|:-:|
| [*mtulio-roles*](#mtulio-roles) | Puppet Business Layer | [stdlib](#stdlib), [mtulio-roles](#mtulio-profiles) |
| [*mtulio-profiles*](#mtulio-profiles) | Puppet Implemantation Layer | [stdlib](#stdlib), [mtulio-linux](#mtulio-linux), [mtulio-ssh](#mtulio-ssh), [mtulio-zabbix](#mtulio-zabbix), [mtulio-dnssec](#mtulio-dnssec) |
| [*mtulio-linux*](#mtulio-linux) | Configure Linux standard | [stdlib](#stdlib) |
| [*mtulio-ssh*](#mtulio-ssh) | Configure SSH server (sshd) | [stdlib](#stdlib) |
| [*mtulio-zabbix*](#mtulio-zabbix) | Configure Zabbix Agent | [stdlib](#stdlib), [firewall](#firewall) |
| [*mtulio-dnssec*](#mtulio-dnssec) | Configure BIND server with DNSsec | [stdlib](#stdlib), [firewall](#firewall) |
---
## _**PUBLISHED**_ modules [mtulio]

### [mtulio-roles]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/roles)
* [GitHub repository](https://github.com/mtulio/puppet-mod-roles)

### [mtulio-profiles]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/profiles)
* [GitHub repository](https://github.com/mtulio/puppet-mod-profiles)

### [mtulio-linux]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/linux)
* [GitHub repository](https://github.com/mtulio/puppet-mod-linux)

### [mtulio-ssh]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/ssh)
* [GitHub repository](https://github.com/mtulio/puppet-mod-ssh)

### [mtulio-zabbix]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/zabbix)
* [GitHub repository](https://github.com/mtulio/puppet-mod-zabbix)

### [mtulio-dnssec]
* [Puppet forge](https://forge.puppetlabs.com/mtulio/dnssec)
* [GitHub repository](https://github.com/mtulio/puppet-mod-dnssec)

---
## _**LOCAL**_ modules [mtulio - DevOps project](https://github.com/mtulio/DevOps)

No modules described here.

---
## _**EXTERNAL**_ modules

### [stdlib]
* [Puppet forge](https://forge.puppetlabs.com/puppetlabs/stdlib)

---

## REFERENCES

* [Markdown Here](https://github.com/adam-p/markdown-here/wiki) is a very nice repo to Markdown beginners. ;)