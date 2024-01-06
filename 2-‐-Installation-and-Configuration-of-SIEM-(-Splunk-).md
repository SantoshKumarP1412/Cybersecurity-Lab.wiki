**# Steps to Install and Configure Splunk**

* First of all install Splunk Enterprise on your host OS can be windows, kali Linux , Mac

* After Installing setup with Username and Password in Splunk Enterprise

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/00120e7f-1210-4101-ac96-87cac680bf21)

* Go into Settings and Configure the universal forwarder to send data to the Splunk Enterprise indexer by adding a new receiving port as 9997

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/c6ad2a93-31d5-4cc2-a60c-028dd6c866b1)

* Now Start Installing Universal Forwarder in the system.

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/4cf75f56-eb36-4f33-a833-7673dd0e89b8)

* Now start with accepting license and set up username and Password

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/7284c518-5caf-45c8-8248-3cb5bcbf2497)

* Now Configure with 2 parameters

1. ./splunk add forward-server :9997

2. ./splunk set deploy-poll : (This you have to enable on Universal Forwarder where host ip address will be of the system on which universal forwarder is downloaded and management port no. you have to specify)

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/77c77f2a-3a6d-4590-9f23-c3563aa20535)

* Add monitor log

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/c8d8c5ce-3bb4-4110-aed8-3e244a45c1d7)

* After restarting splunk we can get the logs on splunk enterprise.

![image](https://github.com/SantoshKumarP1412/Cybersecurity-Lab/assets/140537888/9b615c37-f367-44c4-9a4a-ff90f8b77eb6)


