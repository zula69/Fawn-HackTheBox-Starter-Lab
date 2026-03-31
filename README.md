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
![vpn](https://github.com/user-attachments/assets/1eb795e9-5ab7-4732-811c-2b81d0296ac6)


### Step 2-verify connectivity
![ping](https://github.com/user-attachments/assets/7cf3a81c-498f-4005-8bf1-66be714f3b4a)

### Step 3-Enumerate the Target
![nmap](https://github.com/user-attachments/assets/2ed55376-7f11-4988-a2d3-ceaf85a3a087)

### step 4-Exploit Telnet
![telnet](https://github.com/user-attachments/assets/e91f25dd-4ba6-473f-a580-eaf8e65274bc)
![telnet2](https://github.com/user-attachments/assets/4ea2ef91-993b-46ff-b7bc-fc5dd8623a7b)
- someimes, due to the configuration mistakes, some important accounts can be left with blanks passwords. So we can try some typical names such as admin, root, administrator etc.


### Step 5-Capture the flag
![flag](https://github.com/user-attachments/assets/2cd94e9f-299e-40ea-abc4-275d8329506a)



