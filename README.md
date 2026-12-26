# SDN-based-firewall

A software firewall implemented in an SDN controller (Ryu, OpenFlow 1.3). One Open vSwitch protects a simulated company network, and the controller decides which traffic is allowed and intalls the decisions on the switch as flow rules. Tested on a virtuzl network build with Kathara.
Project part of the *Next Generation Networks* course, University of Trento.

![Network topology](docs/topology.png)

## Network Topology
The company LAN (10.0.0.0/24) sits behind the switch 's1'. External hosts ('User' and 'attacker') reach it through the router 'r1' and are on separate subnets. The controller talks to the switch over a seperate control network (192.168.100.0/24) that is not part of the bridge.
 
| Device | Address | Role |
|---|---|---|
| controller | 192.168.100.2 | Ryu application |
| s1 | 192.168.100.1 (control network only) | Open vSwitch, fail mode secure |
| pc1, pc2 | 10.0.0.1, 10.0.0.2 | internal workstations |
| db | 10.0.0.3 | database |
| web | 10.0.0.4 | web server |
| r1 | 10.0.0.254 / 192.168.1.1 / 192.168.2.1 | border router |
| user | 192.168.1.10 | external user |
| attacker | 192.168.2.20 | external attacker |

### Features

- Learning switch (reactive MAC learning, flow installation)
- Static firewall rules
- Timed rules
- Dynamic rules (port scan and flood detection)


### Built with 
Ryu, OpenFlow 1.3, Open vSwitch, Kathara (Docker), Wireshark

## Getting started 

### Requirements

- Docker
- Kathara 
- A web browser (Wireshark runs in a container, at http://localhost:3000)


### Simulation




# copyright
Controller is based on simple_switch_13.py file that was given in NGN lab