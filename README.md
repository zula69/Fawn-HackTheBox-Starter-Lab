# Fawn-HackTheBox-Starter-Lab


## Objective

The objective of the Fawn lab is to introduce basic FTP enumeration and access techniques. We can learn how to :

- Identify an FTP service on a target machine
- Connect to it using anonymous login
- Navigate directories and retrieve files
- Capture sensitive data 

### Skills Learned
- Basic network scanning (using tools like Nmap)
- Understanding the FTP protocol (File Transfer Protocol)
- Anonymous login exploitation
- File enumeration and downloading
- Reading and extracting sensitive information from files


### Tools Used

- Kali Linux -used as the attacker pc
- Nmap –used to scan open ports
- FTP client (terminal FTP command)
- openvpn -used to connect to HTB environment 

## Steps

### Step 1 -connet to the HTB network via openvpn
![vpn](https://github.com/user-attachments/assets/07edb74a-f40a-4b18-9cd5-a7561dc1fb5c)

### Step 2 -verify connectivity
![ping](https://github.com/user-attachments/assets/d0e6591f-17d0-49c0-86e9-9cb53fec5094)

### Step 3 -Enumerate the Target
![nmap](https://github.com/user-attachments/assets/22aa3451-78c9-452b-b51f-1786c4523c57)

### step 4 -Verify the status of the ftp
![Verifying FTP](https://github.com/user-attachments/assets/87b9e655-518c-4c1f-bc8e-31baaf3d33f7)

### Step 5-Connect to ftp 
![connect to ftp](https://github.com/user-attachments/assets/a4323a84-03ae-4910-ba95-364c812773b2)

### step 6-Login to ftp
![login to ftp](https://github.com/user-attachments/assets/94112694-9575-4ddd-8cf5-b98c101f5451)

- A typical misconfiguration for running ftp services allows an anonymous account to access the service like any other authenticated user. So i used the anonymous as the username here.

### step 7-List and access the files
![Accessing the files](https://github.com/user-attachments/assets/99455a5b-0f66-4ddb-a353-17ae1298d06d)

### Step 8-Download the file
![downloading the file](https://github.com/user-attachments/assets/bbb651a9-5e51-4f8e-b80d-cde355e39beb)

### step 8-Read the flag.txt
![cat](https://github.com/user-attachments/assets/fe93bc7c-a64d-46f2-91a4-8b7377ed3873)

