## Problem
```
glacierprotocol.github.io# make
Deploying website
e3f5a4fe806f30ae8947fb6ecdf427501465895725d7e8510a0b5ecd9250e0b5
docker: Error response from daemon: Ports are not available: listen tcp 0.0.0.0:4001: bind: An attempt was made to access a socket in a way forbidden by its access permissions.
```
## Solution
```
net stop winnat
```
Reference: https://superuser.com/questions/1579346/many-excludedportranges-how-to-delete-hyper-v-is-disabled