Setting up the router
int fa(port) or int serial(port)
Ip address [ip address][subnet mask]
No shut
exit


Configure the route:
For every router do this for every network outside the router
Enable
conf t
ip route [network address to reach] [subnet mask] [router Ip address]
