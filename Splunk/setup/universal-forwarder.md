# Install Universal Forwarder
### Goal  

1. Install Splunk Universal Forwarder on the Debian 13 virtual machine.
2. Configure the forwarder to collect system and security logs.
3. Configure log forwarding to the Splunk Enterprise indexer.
4. Deploy the components in a fully virtualized and containerized environment.

### Diagram
```mermaid
flowchart TB
    subgraph MAC["Host - macOS"]
        direction LR
        DOCKER["Splunk Enterprise in Docker container<br/>Splunk Indexer and Search Head"]
        VM["Debian 13 VM<br/>Splunk Universal Forwarder"]
        VM -->|"Forwarded Logs"| DOCKER
    end
```
### Setup
Debian 13 VM
Visit splunk.com and login to find the universal forwarder download. 
Download Splunk forwarder for linux arm64 architecture .deb

```
cd ~/Downloads
sudo chmod +x ./splunkforwarder-10.6.2.5-b07ce3b48d58-linux-arm64.deb
```
Accept license and start.
```
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```
Create an admin password when prompted.  

Start at universal forwarder at boot. 
```
debian@Target:~$ sudo /opt/splunkforwarder/bin/splunk enable boot-start -systemd-managed 0
Init script installed at /etc/init.d/splunk.
Init script is configured to run at boot.
```

Tell Universal Forwarder the IP of the indexer.
```
cd /opt/splunkforwarder/etc/system/local/
sudo nano outputs.conf
[tcpout]
defaultGroup = splunk_server

[tcpout:splunk_server]
server = 192.168.1.108:9997 
```
After making changes to Splunk, restart the service to take effect.
```
sudo systemctl restart SplunkForwarder
```

Now for local configuration files in debian. Local directory file configurations will override default directory configs. 
cd /opt/splunkforwarder/etc/system/local/
inputs.conf gives Splunk a list of file types to forward. Inputs.conf is present in defaults directory but missing in the local directory. Copy over defaults to local directory. 

```
sudo nano inputs.conf
[monitor:///var/log/auth.log]
index = main
[monitor:///var/log/kern.log]
index = main
[monitor:///var/log/alternatives.log]
index = main
[monitor:///var/log/apt/history.log]
index = main
[monitor:///var/log/dpkg.log]
index = main
```

After making changes to Splunk, restart the service to take effect.
```
sudo systemctl restart SplunkForwarder
```
### View

Login to the Web Management page on localhost:8000
Navigate to Settings > Data > Forwarding and receiving > Receive data
Ensure Listen on this port 9997 is Enabled

Go to Apps > Search & Reporting
New Search : index=main
