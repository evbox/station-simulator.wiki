Console tool supports user interactions with running stations: plug cable, unplug cable, authorize token, etc.
It launches as part of the station simulator project, and is available for user input.

**List of available actions**

Press `Enter` to see a list of available stations.
To switch between stations enter station's id (e.g. 1, 2, 3) and press `Enter`. 

`plug {evseId} {connectorId}` plug cable in a given connector (e.g. `plug 2 1`)

`unplug {evseId} {connectorId}` unplug cable from a given connector (e.g. `unplug 2 1`)

`auth {tokenId} {evseId}` authorize token at given evse (e.g. `auth 045918E24B4D80 1`)

`stat` show state of selected station