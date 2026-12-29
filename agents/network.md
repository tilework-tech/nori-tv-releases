# Find and reach the TV

The computer you run on must be on the same local network as the TV.

## Find it

Ask the network before you ask the user. The TV must be on: many are unreachable while they sleep.

| Look for | How | Tells you |
|---|---|---|
| Fire TV, and many other TVs | SSDP `M-SEARCH` for `urn:dial-multiscreen-org:service:dial:1`, then get the `LOCATION` address in the answer. On a Fire TV it is `http://TV_IP:60000/dd.xml` | Its name (`friendlyName`), maker and model. This works with debugging off |
| Roku | SSDP `M-SEARCH` for `roku:ecp`, then `http://TV_IP:8060/query/device-info` | Its name, model, Roku OS version, and whether Developer Mode is on |
| Android TV, Google TV | mDNS `_googlecast._tcp`, or `_adb-tls-connect._tcp` once Wireless debugging is on | Its name and model |

- A Fire TV built into a television gives the television's maker and model, not "Amazon".
- **No answer to discovery proves nothing.** Containers, WSL, VPNs, firewalls and some routers drop multicast. Check the devices this computer already knows (`arp -a`, `ip neigh`), then look in its own subnet for the ports above and 5555.
- **More than one match?** Ask which TV they mean, by the names you found.
- **Nothing at all?** Then ask for the address. Fire TV: **Settings → My Fire TV → About → Network**. Roku: **Settings → Network → About**.

## Tell the problems apart

Try a TCP connection to the port you need: 5555 for a Fire TV, 8060 and 80 for a Roku.

| You see | It means | Do |
|---|---|---|
| Open | Ready | Go on |
| Refused at once | The TV is there, and debugging or Developer Mode is off | Help the user turn it on, as in the guide for the device |
| No answer, but the other ports of the TV answer | A firewall between you and that port, often on this computer or a VPN | Check the VPN and the firewall yourself |
| No answer at all | The TV sleeps, its address changed, or it is on another network | Ask the user to wake it with the remote, then find it again |
| You reach the router but no other device | A guest network, or a router that keeps devices apart ("AP isolation") | Ask them to put the computer and the TV on the same main network |
