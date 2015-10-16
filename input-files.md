
Babel2 takes 3 main input files
 - [hosts] Standard Ansible Inventory File
 - [topology.yaml] List of all physical connections
 - [configuration.yaml] All information regarding L2 Networks that needs to be deploy
  
>All files are located under input/

## hosts
The hosts file (or inventory) file is a standard Ansible inventory file
All devices that are part of the DC network must be defined and classified in this file

Leveraging Ansible inventory file groups capabilities, devices must be divided into 2 main groups
 - *aggregation* : 2 devices (and only 2), must be QFX10000
 - *access* : list of subgroups of a pair of TOR devices

The access group must be composed of sub-groups, and each of these sub-groups must
be composed of exactly 2 devices. These subgroups are used to pair of devices that will form a MC-LAG

In addition to these 2 groups, a group "all", composed of groups "aggregation" and "access" is mandatory

Example  
```
[aggregation]
qfx10002-01
qfx10002-02

[access:children]
access01
access02
access03

[access01]
qfx5100-01
qfx5100-02

[access02]
qfx5100-03
qfx5100-04
```

## topology.yaml
The topology file is used to list all physical links information, for both:
 - Between Devices > "internal_links"
 - Between TOR and Servers > "external_links"

To reflect these two type of links, the file is divided into 2 parts.

>This file accept Jinja2 templates syntax in order to be able to insert some logic
>one example might be the creation of a loop in order to avoid creating all links between devices manually

#### internal_links
The internal_links section list all point-to-point links between all devices (aggregation and access)
each link must be define with two entries '<dev> <int>' inside a square bracket '[]', separated with a comma ','
```yaml
    - [ <device 1> <interface dev1>, <device 2> <interface dev2> ]
```
#### external_links
The external_links section list all Aggregate Links (AE) connected to external resources (type server)
For each external resource,
 - it's possible to define 1 or more physical links
 - A unique name has to be assign to identify the Link later
The assumption is that all links will belong to the same pair of access devices in order to create a logical interface.

```yaml
    <name>: [ <device 1> <interface1 dev1>, <device 1> <interface 2 dev1>, <device 2> <interface1 dev2>, <device 2> <interface2 dev2> ]
```

#### Example
```yaml
internal_links:
## Agg to Access
    - [ qfx5100-01 et-0/0/48, qfx10002-01 et-0/0/0 ]
    - [ qfx5100-01 et-0/0/49, qfx10002-02 et-0/0/0 ]

## Agg to Agg
    - [ qfx10002-01 et-0/0/14, qfx10002-02 et-0/0/14 ]
    - [ qfx10002-01 et-0/0/15, qfx10002-02 et-0/0/15 ]

external_links:
    to server 01: [ qfx5100-01 et-0/0/49, qfx5100-01 et-0/0/50, qfx5100-02 et-0/0/50 ]
    to server 02: [ qfx5100-01 et-0/0/49, qfx5100-01 et-0/0/50, qfx5100-02 et-0/0/51 ]
```


## configuration.yaml
The configuration file centralize all information not related to inventory or physical connections
Mainly it contains information about L2 domain (vlans) : vlan-id, subnet, where to deploy etc ...
In addition to the L2 part, some global parameters can be defined in this configuration file

>This file accept Jinja2 templates syntax in order to be able to insert some logic
>one example might be the creation of a loop in order to avoid creating all vlans manually

#### Vlans configuration
Each vlans configured on the system must have the following information
description and network are optional

```yaml
vlans:
    <vlan name>:
        id: <vlan ID>
        links: [ <external link name>, <external link name> ]
        description: <description>      (optional)
        network: <subnet>/<mask>        (optional)
```

#### Global parameters
Here is the list of para
```yaml
global:
    default_gw_ip:  { type: integer, default: 1  }
    router_ips:     { type: list, mandatory: 1, default: [2,3,4,5] }
    base_mac_addr:  { type: string, mandatory: 0, default: '00:11:22:33:44:'} # Add Regex to validate format
    mc_lag_mode:    { type: string, mandatory: 0, default: 'active-active', values: ['active-active', 'active-passive'] }
    iccp_vlan_name: { type: string, mandatory: 0, default: 'ICCP_VLAN' }
    iccp_vlan_id:   { type: integer, mandatory: 0, default: 1 }
    icl_interface:  { type: string, mandatory: 0, default: 'ae0' }
    gen_file_name:  { type: string, mandatory: 0, default: 'generated_by_babel2.yml' }
```
