# Configuration for Linux (Localhost)
To use phantomsocks on the **hosted machine itself**.
## Set up systemd-resolve

`sudo systemd-resolve --interface=DesignatedNetworkCard --set-dns=127.0.0.1 --set-domain=Localhostname.local` 

(Please replace **Localhostname** with the result of `hostname -f`, and replcae **DesignatedNetworkCard** with the name of a particular network interface)

## Set up NAT rule

`sudo iptables -t nat -A OUTPUT -d 6.0.0.0/8 -p tcp -j REDIRECT --to-port 6` (if this do not work, replace `iptables` with `iptables-legacy`)

## Execute phantomsocks

`sudo ./phantomsocks -device DesignatedNetworkCard -dns 127.0.0.1:53 -redir :6 -conf NameoftheConfigFile`

(Again, replace **DesignatedNetworkCard** with the name of the particular network interface)



