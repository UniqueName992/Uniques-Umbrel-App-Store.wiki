## 
The DIYHue web app requires to be bound to port 80 to sync with most apps / entertainment sync. Because Umbrel also binds to port 80, it's necessary to assign a second IP for DIYHue.

This requires your setup to support [promiscuous mode](https://en.wikipedia.org/wiki/Promiscuous_mode) which may be difficult in nested virtualised environments.

If installed successfully, DIYHue will be reachable both from the umbrel IP at port 8482 and a second configurable IP.

## Static IP Configuration
When first installed the script will look for a file at `<umbrel root>/data/storage/conf/diyhue/net.json`. The default path is `~/umbrel/data/storage/conf/diyhue/net.json`.

If this file does not exist when DIYHue is installed, the script will guess at probable values which may work with an IP of Umbrela IP + 12, and generate the file with the guessed values.

The file takes the following format:

```json
{
  "interface": "ens33",
  "subnet": "192.168.0.0/16",
  "gateway": "192.168.1.1",
  "IP": "192.168.0.118"
}
```

These details must match your home network configuration. These can be queried by using `ip a` and `ip route` in terminal and checked. Choose a new IP which is spare and valid for your network.

The new IP will be shown in the username field on the store page.

## Syncing with other Umbrel Apps (e.g. Home Assistant)
You must use the normal Umbrel IP and Port 8482 to talk to any other services running on the same machine. This is due to security hardening at the kernel level.

## My phone app / TV won't sync!
Make sure you are using the second IP given in the username field. IF this doesn't work try configuring a different known spare IP address. and ensuring it's pingable.

## The app says the hub needs an update!
Update the software version and API version on the bridge page of the web UI. See link on that page for the latest values.
