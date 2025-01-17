# Part 1: Verify Access to the GOAD Environment

Log into the lab environment (forensiclab.champlain.edu) and ensure you have access to and can log into these VMs:

* GOAD 5 VMs
* Windows 11 Client
* Kali Linux VM
* Ubuntu VM

![image](https://github.com/user-attachments/assets/2cd4f9df-55d0-4012-a46a-578c1844a0e1)

For the GOAD VMs, you may find them here:

https://github.com/Orange-Cyberdefense/GOAD/blob/main/ad/GOAD/data/config.json

Deliverable #1 - Show proof that you have successfully accomplished all of the tasks above.

GOAD-DC01:

![image](https://github.com/user-attachments/assets/f65c254f-d713-42df-9db3-9573ce0d0c0d)

GOAD-DC02:

![image](https://github.com/user-attachments/assets/bbc70a66-e8f5-473e-8de7-2f1537d50247)

GOAD-DC03:

![image](https://github.com/user-attachments/assets/7a5bbcbc-b717-437e-91da-400effd42133)

GOAD-SRV02:

![image](https://github.com/user-attachments/assets/a0fab909-d166-41d8-abca-aab369d1087b)

GOAD-SRV03:

![image](https://github.com/user-attachments/assets/e59ab3a3-e3f8-46ef-bf5c-9fa28414052b)

Windows 11 Client:

![image](https://github.com/user-attachments/assets/815382a2-cbe8-46a9-89f7-d698bfb6f409)

Kali Linux VM:

![image](https://github.com/user-attachments/assets/ed5286d9-c8e9-4e9d-a71f-c73aab54d234)

Ubuntu VM:

![image](https://github.com/user-attachments/assets/023954a1-9445-4c75-a67e-ec41957d7213)

# Part 2: Install Sysmon and Configure Logging

We will be installing sysmon on all Windows systems in the environment. We will be doing this with sysmon config pusher.

We will be using **Win11** for this. Download the program from: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

![image](https://github.com/user-attachments/assets/488c42c3-6cce-4f16-b70a-51cafea25c2a)

Go ahead and download and extract

