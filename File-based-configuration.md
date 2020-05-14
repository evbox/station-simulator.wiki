**Configuration file sample**
```YAML
socketConfiguration:
  callTimeoutMs: 1000
  connectTimeoutMs: 1000
  readTimeoutMs: 1000
  writeTimeoutMs: 1000
  pingIntervalMs: 1000
stations:
  - id: EVB-P17390866
    evse:
      count: 1
      connectors: 1
      status: Reserved
    meterValuesConfiguration:
      sendMeterValuesIntervalSec: 10
      consumptionWattHour: 100
    componentsConfiguration:
      txCtrlr:
        evConnectionTimeOutSec: 120
        txStartPoints:
          - Authorized
          - EVConnected
        txStopPoints:
          - Authorized
  - id: EVB-P18090564
    evse:
      count: 1
      connectors: 2
    meterValuesConfiguration:
      sendMeterValuesIntervalSec: 20
      consumptionWattHour: 150
    componentsConfiguration:
      txCtrlr:
        evConnectionTimeOutSec: 120
      
```

### Secure connection

You can use secure web-sockets to connect to CSMS. Basic authentication password must provided in HEX format. Sample:

```bash
./gradlew run -Parguments="wss://${ocpp_endpoint_url} --configuration {configuration_body}"
```

**Configuration file sample**
```YAML
stations:
  - id: EVB-P17390866
    evConnectionTimeOutSec: 120
    evse:
      count: 1
      connectors: 1
    componentsConfiguration:
      securityCtrlr:
        basicAuthPassword: 0123ab
      txCtrlr:
        evConnectionTimeOutSec: 120
  - id: EVB-P18090564
    evse:
      count: 1
      connectors: 2
    componentsConfiguration:
      securityCtrlr:
        basicAuthPassword: 6789cd
      txCtrlr:
        evConnectionTimeOutSec: 60
      
```

**Sample usage**

`./gradlew run -Parguments="ws://{ocpp_endpoint_url} --configurationFile ./configuration.yml"`
