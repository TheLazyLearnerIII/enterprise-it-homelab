# Splunk SIEM Setup 

## Environment Details

### Settings and Value
- SIEM Server: SIEM01
- SIEM IP Address: 192.168.56.102
- Splunk Web Interface: http://192.168.56.102:8000
- Splunk Recieving Port: 9997
- Monitored Endpoints: DC01, Client1

## Step 1 - Deploy Ubuntu Server
1. Created Ubuntu Server 22.04 VM in VirtualBox
2. Allocated 4GB RAM, 2 CPUs, 50GB disk
3. Set network adapter to Host-Only
4. Set static IP: 192.168.56.102
5. Installed OpenSSH server during setup

## Step 2 - Install Splunk Enterprise
1. Downloaded Splunk Enterprise free tier (.deb package)
2. Added NAT adapter temporarily for internet access
3. Installed using these commands:
    ```
    sudo dpkg -i splunk*.deb
    ```
    Fixed permissions:
    ```
    chmod -R 777 /opt/splunk
    ```
    Started Splunk:
    ```
    /opt/splunk/bin/splunk start --run-as-root
    ```
    Enabled boot start:
    ```
    /opt/splunk/bin/splunk enable boot-start --run-as-root

## Step 3 - Configured Splunk Receiving
1. Logged into Splunk web interface
2. Navigated to Settings → Forwarding and Receiving
3. Configured receiving port: 9997

## Step 4 - Install Universal Forwarder on DC01
1. Downloaded Splunk Universal Forwarder (Windows 64-bit)
2. Installed with receiving indexer: 192.168.56.102:9997
3. Created inputs.conf:
    ```
    [WinEventLog://Security]
    index = main
    disabled = false

    [WinEventLog://System]
    index = main
    disabled = false

    [WinEventLog://Application]
    index = main
    disabled = false
    ```
4. Verified active forwarder server connection

## Step 5 - Install Universal Forwarder on Client1
1. Repeated same process as DC01
2. Created inputs.conf with the same WinEventLog
3. Verified logs flowing into Splunk

## Step 6 - Validate Security Event Detection 
1. Simulated failed logins using runas command
2. Triggered account lockouts
3. Created new AD user accounts
4. Verified all events detected in Splunk