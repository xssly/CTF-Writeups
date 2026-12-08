# hascrack

** Category: Cryptography
** Difficulty: Easy

## Challenge Description
I was given a netcat connection command. I investigated it by entering the command. There was an encrypted password needed that appears to be in an MD5 format.
## Tools Used
- hashcat

## Solution

### Step 1: Open the netcat connection command
nc chatelaine.cylabacademy.net 12723

### Step 2: Saved the hash to .txt file
created hash.txt in nano

bash:
nano hash.txt

### Step 3: Open wordlists
bash:
ls /usr/share/wordlists/

found rockyou.txt.gz file

### Step 4: Unzip the file
bash:
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz

### Step 5: Decrypt the hash
bash: hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

password: password123

Another hash that needs to be cracked appeared: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3

### Decrypt hash2
create hash2.txt using nano

The hash appears to have 40 characters, with a strong possibility of using SHA-1 algorithm

bash: 
hashcat -m 100 - a 0 hash2.txt /usr/share/wordlists/rockyou.txt

password: letmein

Yet another hash appeared: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745

### Decrypt hash3
create hash3.txt 

The hash appears to have 64 characters, which suggests that it uses SHA-256 algorithm

bash:
hashcat -m 1400 - a 0 hash2.txt /usr/share/wordlists/rockyou.txt

password: qwerty098

flag: academy{UseStr0nG_h@shEs_&PaSswDs!_35c6b1f4}

