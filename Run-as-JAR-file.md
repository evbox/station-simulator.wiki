Build it:
```bash
./gradlew build && tar -zxvf simulator-core/build/distributions/simulator-core-shadow.tar
```

Run with file-based configuration:
```bash
java -jar simulator-core-shadow/lib/simulator-core.jar ws://${ocpp_endpoint_url} --configurationFile ./configuration.yml
```
Run with command-line configuration:
```bash
java -jar simulator-core-shadow/lib/simulator-core.jar ws://${ocpp_endpoint_url} --configuration "{'stations':[{'id':'EVB-P17390866','evse':{'count':1,'connectors':1}}]}"
```
