### 1. Add Port Forwarding Rules  
So that the reverse proxy can be reached remotely, we need 2 port shares in the FRITZ!Box.  
See: [Add Port Forwarding Rules](FRITZ!Box-Configuration-%7C-Add-Port-Forwarding-Rules)  

### 2. Enable TR 064
In order for the statistics to be retrieved in the FRITZ!Box in the first place, TR-064 must be activated.  
See: [Enable TR 064](FRITZ!Box-Configuration-%7C-Enable-TR-064)

### 3. Add User
You can create a new user if you want.  
For security reasons I recommend to create a new user for the exporter.   
See: [Add User](FRITZ!Box-Configuration-%7C-Add-User)  

### 4. External Access to the FRITZ!Box  
To gain remote access to the FRITZ!Box, you need one of the following options:
- Direct access from your remote server to the FRITZ!Box itself.
- A FRITZ!Box connected to MyFRITZ!
- A dynamic DNS configured in your FRITZ!Box (See [here](FRITZ!Box-Configuration-%7C-Configure-DynamicDNS))
- A static IPv4 address