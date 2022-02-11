# Configuration for Linux (Localhost)
To use phantomsocks on the hosted machine itself.
## Set up systemd-resolve

`sudo systemd-resolve --interface=DestinatedNetworkCard --set-dns=127.0.0.1 --set-domain=Localhostname.local` 

(Please replace **Localhostname** with the result of `hostname -f`, and replcae **DestinatedNetworkCard** with the name of a particular network interface)
