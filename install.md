
## Dependencies
- Python 2.7
- Ansible 1.7 or later
- Junos py-junos-eznc
- Junos Module for Ansible
- Defconf ver 0.2.0 or later

## How to install

On Ubuntu
```
sudo apt-get install python-pip python-dev python-lxml git -y
sudo pip install PyYAML jinja2 paramiko junos-eznc defconf
sudo pip install ansible
sudo ansible-galaxy install Juniper.junos
git clone https://github.com/JNPRAutomate/junos-babel2.git
```

## Use Vagrant and the NetDevOps VM

If you don't have a server available to install Ansible, it's possible to use
a VM pre-packaged with Ubuntu and Ansible. This VM can be easily deploy on a laptop using Vagrant
As a pre-requisite you need to install Vagrant and Virtualbox
- Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
- Install [Vagrant](https://www.vagrantup.com/)

To download and start the VM
```
vagrant init juniper/netdevops
vagrant up --provider virtualbox
```
