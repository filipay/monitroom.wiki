# API

## GET

### /api/devices OR /api/devices/live 
Returns a list of devices currently connected to the network.
### /api/devices/all
Returns all devices that have joined the network.
### /api/cpu
Returns a live CPU load for 1, 5 and 15 minute averages.
### /api/speed
Returns average download and upload speed
## Queries
Each of the above APIs can be queried for their logs.
Example: 
`/api/cpu?from=0&until=10&limit=10`
## PUT

### /api/devices/:mac
Edit the name of a specific device.