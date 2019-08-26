You can run the simulator by providing configuration directly using the command line:

```bash
./gradlew run -Parguments="ws://${ocpp_endpoint_url} --configuration {configuration_body}"
```

Where configuration body is, an inline JSON-like configuration, with single-quotes around variable names.

**Sample configuration_body**

```
{'stations':[{'id':'EVB-P17390866','evse':{'count':1,'connectors':1}}]}
``` 

**Sample usage**

Starts the simulator with one station, which has a single EVSE and a single connector attached to it:

`./gradlew run -Parguments="ws://{ocpp_endpoint_url} --configuration {'stations':[{'id':'EVB-P17390866','evse':{'count':1,'connectors':1}}]}"`
