### Login
Login to your FRITZ!Box (Mostly by visiting http://fritz.box/)  


### Forwarding Page
1. Click on "Internet"
2. Click on "Freigaben"
![image](https://user-images.githubusercontent.com/13904220/224428128-aa812159-1932-49d9-9c00-ac1510b3b109.png)


### Adding a new port-forwarding
1. Click on "Gerät für Freigaben hinzufügen"
![image](https://user-images.githubusercontent.com/13904220/224428148-2a9212fa-cb2d-4d9f-9500-9d90ef4912c2.png)


### Device selection
1. Select the device, where the Reverse Proxy will be installed.
2. Add new rule
![image](https://user-images.githubusercontent.com/13904220/224428168-b9783e12-afdb-4231-a29f-be163e91cd29.png)


### Rule #1 configuration  
1. Choose the classic variant "Portfreigabe". If there are no Options like this, you can skip this step.
2. Set "Andere Anwendung" (the last in the select)
3. Add a description for this rule. I used "FRITZ!Box Exporter - 7001->80"
4. Use "TCP" as protocol, because we only going to use HTTP connections.
5. Define the ports. Here you must enter `7001`
6. Enable the rule
7. Only allow access to this rule over IPv4
8. Save the rule
![image](https://user-images.githubusercontent.com/13904220/224428185-861be61f-eaac-4426-8362-f67f47579fc7.png)


### Rule #2 configuration  
1. Choose the classic variant "Portfreigabe". If there are no Options like this, you can skip this step.
2. Set "Andere Anwendung" (the last in the select)
3. Add a description for this rule. I used "FRITZ!Box Exporter - 7002->80"
4. Use "TCP" as protocol, because we only going to use HTTP connections.
5. Define the ports. Here you must enter `7002`
6. Enable the rule
7. Only allow access to this rule over IPv4
8. Save the rule 
![image](https://user-images.githubusercontent.com/13904220/224428214-3c1c8659-8304-4488-971a-d2a69a9d4d12.png)


### Saving the Port-Forwaring configuration
1. Click on "OK" to save the current configuration.
![image](https://user-images.githubusercontent.com/13904220/224428230-816400b2-6fc0-43c8-8fce-533d2c9a6cc3.png)
