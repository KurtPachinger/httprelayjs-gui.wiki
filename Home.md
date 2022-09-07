Welcome to the httprelayjs-gui wiki!

## Overview
A tool to visualize version control for proxy routes in HTTPRelay-js. 

### Server
* Organize and parse data sessions
* Automatic: reduce duplicates, attempt persist, block inactive
* Manual: purge, increase limit, add test data

### Client
* User object for config and events
* View username, color, and latency
* Send data packets to master for re-distribution
* Receive data packets from head of timeline


```mermaid
flowchart LR;
loadProxy(load assets)
loadServe(load httprelay)
 uid-->proxy
 proxy--yes-->client-->loadProxy-->init
 proxy--no-->server-->loadServe-->init

 GET--log-->SERVE
 SERVE--revlist-->GET

SERVE-->daemon
daemon-->UAC--init,queue-->config
daemon-->auth--prune,latency-->revlist
UAC-->unload/deny-->auth

```