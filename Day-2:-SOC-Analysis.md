# Advent of Cyber: Day 2

### Step 1:
* using elastic IDS to track true positive and false positive alerts 
* filtering for the date and time of the alert (9:00 am - 9:30 am on Dec 1)

![image](https://github.com/user-attachments/assets/bd1c2cae-c643-4ae0-8061-aac43b7aee67)

### Step 2:
* filtering fields to view only necessary information

![image](https://github.com/user-attachments/assets/92d282ae-3264-41e9-a27b-f9f49c268f80)

### Step 3:
* a PowerShell encoded command. Note this for later,

![image](https://github.com/user-attachments/assets/362fff6a-7900-4b24-9e17-78b3c94a6d5b)

### Step 4:
* machine IPs of the successfully logged-in computers

![image](https://github.com/user-attachments/assets/9718feff-fb7d-4d5a-b033-4043ea2dc3ed)

### Step 5:
* looking for failed login attempts

![image](https://github.com/user-attachments/assets/40ccb055-f1b1-4e54-bbc8-c7e2bb1802d3)

### Step 6:
* filtering out the 10.0.11.11 IP address
* found another IP **10.0.255.1**

![image](https://github.com/user-attachments/assets/0d801e3c-3ff6-4d09-b68c-a05134394385)

### Step 7:
* decoding the encoded text to figure out what command was executed for the patch

![image](https://github.com/user-attachments/assets/a5e83c71-8c46-4740-b462-f9ab17e24ef1)
