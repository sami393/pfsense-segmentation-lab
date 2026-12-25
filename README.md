# pfSense Network Segmentation Lab

A VMware home lab that uses pfSense 2.9.0 to separate four internal zones.

![Network diagram](pfsense-lab-diagram-v2.png)

## Zones
| Zone | Subnet | Purpose |
|---|---|---|
| LAN | 192.168.10.0/24 | Employees and admin PC |
| Guest (VLAN20_KALI) | 192.168.20.0/24 | Kali Linux, untrusted |
| DMZ | 192.168.30.0/24 | Web server |
| SOC | 192.168.40.0/24 | Wazuh server |

## Security Policy
- Guest: internet only
- LAN: web access to the DMZ server, SSH from the admin PC only
- DMZ: Wazuh, DNS and web outbound only
- SOC: DNS, NTP and web outbound only

## Configuration
![Interfaces](01-interfaces.png)

![Aliases](02-aliases.png)

## Firewall Rules
### WAN
![WAN rules](03-rules-wan.png)

### LAN
![LAN rules](04-rules-lan.png)

### Guest (Kali)
![Guest rules](05-rules-guest.png)

### DMZ
![DMZ rules](06-rules-dmz.png)

### SOC
![SOC rules](07-rules-soc.png)

## Testing
| From | Test | Expected | Actual |
|---|---|---|---|
| Kali | Open the Wazuh server | Blocked | |
| Kali | Open the pfSense web GUI | Blocked | |
| Kali | Browse the internet | Allowed | |
| Web server | Connect to a listening LAN service on port 443 | Blocked | |
| Non-admin LAN PC | SSH to the web server | Blocked | |
| Admin PC | SSH to the web server | Allowed | |
