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
    meterValuesConfiguration:
      sendMeterValuesIntervalSec: 10
      consumptionWattHour: 100
  - id: EVB-P18090564
    evse:
      count: 1
      connectors: 2
    meterValuesConfiguration:
      sendMeterValuesIntervalSec: 20
      consumptionWattHour: 150
      
```