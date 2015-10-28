
# Quick start

If you want to verify that everything is properly installed and get an idea of how it works you can try to modify existing input file and regenerate configurations

Take a look at either the [topology file]() or the [configuration file]()

#### 1 - Re-generate variables files
```
python babel2.py
```

#### 2 - Re-generate configuration files
```
For MC-LAG : ansible-playbook -i input/hosts mclag.all.p.yaml
For JFD : ansible-playbook -i input/hosts jfd.all.p.yaml
```

Newly generated configurations file with your modification will be available in config/ directory

>You probably won't be able to push these configurations to real devices but it will give you a good idea of how the tool works

# Starting Guide

In order to generate and push configuration to real devices you'll need to customize few more files

In addition to the 3 main inputs files located under [input/](https://github.com/JNPRAutomate/junos-babel2/tree/master/input)

You'll need to modify

 - Management Ip address for each device inside host_vars/<device>/main.yaml.   The folder name need to match the name in the inventory file
 - Global Variables file [groups_var/all.yaml](https://github.com/JNPRAutomate/junos-babel2/blob/master/group_vars/all.yaml). it contains all information necessary to configure the device management (DNS, NTP, etc ...)

>Make sure you can ping and access all devices


#### 1 - Re-generate variables files
```
python babel2.py
```

#### 2 - Re-generate configuration files
```
For MC-LAG : ansible-playbook -i input/hosts mclag.all.p.yaml
For JFD : ansible-playbook -i input/hosts jfd.all.p.yaml
```

Please refer to
- the [list of playbooks](https://github.com/JNPRAutomate/junos-babel2/wiki/playbooks)
- the [list of roles](https://github.com/JNPRAutomate/junos-babel2/wiki/roles)
