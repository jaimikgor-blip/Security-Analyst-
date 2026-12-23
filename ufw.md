# ufw

usdo apt install ufw

ufw allow ssh 
Rule updated
Rule updated (v6)

ufw deny http 
Rule updated
Rule updated (v6)

ufw allow from 192.168.230.167 to any port 22
Rule updated

ufw deny from 192.168.230.167 to any port 80 
Rule updated

ufw status verbose                          
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22                         ALLOW IN    192.168.230.167           
80                         DENY IN     192.168.230.167           
22/tcp                     ALLOW IN    Anywhere                  
80/tcp                     DENY IN     Anywhere                  
22/tcp (v6)                ALLOW IN    Anywhere (v6)             
80/tcp (v6)                DENY IN     Anywhere (v6)             

vim /home/jaimik/ufw/ufw_configuration.sh 

#!/bin/bash
# ufw_configuration.sh
# Applies UFW firewall rules in sequence.
# Run with: sudo bash ufw_configuration.sh

set -e  # Stop immediately if any command fails

# Ensure the script is run as root
if [ "$EUID" -ne 0 ]; then
    echo "[!] Please run as root: sudo bash $0"
    exit 1
fi

echo "[*] Configuring UFW firewall..."

# 1. Set default policies
echo "[*] Setting default policies (deny incoming, allow outgoing, deny routed)..."
ufw default deny incoming
ufw default allow outgoing
ufw default deny routed

# 2. Allow essential services (adjust to your environment)
echo "[*] Allowing SSH (with rate limiting to mitigate brute force)..."
ufw limit 22/tcp

echo "[*] Allowing HTTP (port 80)..."
ufw allow 80/tcp

# 3. Additional Rule 1: Allow HTTPS
echo "[*] Allowing HTTPS (port 443)..."
ufw allow 443/tcp

# 4. Additional Rule 2: Deny a specific IP range
# Replace 203.0.113.0/24 with the actual range you want to block.
BLOCKED_RANGE="203.0.113.0/24"
echo "[*] Denying traffic from $BLOCKED_RANGE..."
ufw deny from "$BLOCKED_RANGE"

# 5. Optional hardening: deny legacy/insecure ports found in the scan
echo "[*] Denying insecure legacy services (Telnet 23, SMB 139/445)..."
ufw deny 23/tcp
ufw deny 139/tcp
ufw deny 445/tcp

# 6. Enable the firewall
echo "[*] Enabling UFW..."
ufw --force enable

# 7. Reload and display final rules
echo "[*] Reloading UFW..."
ufw reload

echo "[*] Current UFW status:"
ufw status numbered

echo "[+] UFW configuration complete."

cd /home/jaimik/ufw 

chmod 777 ufw_configuration.sh

./ufw_configuration.sh 
[*] Configuring UFW firewall...
[*] Setting default policies (deny incoming, allow outgoing, deny routed)...
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
Default routed policy changed to 'deny'
(be sure to update your rules accordingly)
[*] Allowing SSH (with rate limiting to mitigate brute force)...
Rule updated
Rule updated (v6)
[*] Allowing HTTP (port 80)...
Rule updated
Rule updated (v6)
[*] Allowing HTTPS (port 443)...
Rule added
Rule added (v6)
[*] Denying traffic from 203.0.113.0/24...
Rule added
[*] Denying insecure legacy services (Telnet 23, SMB 139/445)...
Rule added
Rule added (v6)
Rule added
Rule added (v6)
Rule added
Rule added (v6)
[*] Enabling UFW...
Firewall is active and enabled on system startup
[*] Reloading UFW...
Firewall reloaded
[*] Current UFW status:
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22                         ALLOW IN    192.168.230.167           
[ 2] 80                         DENY IN     192.168.230.167           
[ 3] 22/tcp                     LIMIT IN    Anywhere                  
[ 4] 80/tcp                     ALLOW IN    Anywhere                  
[ 5] 443/tcp                    ALLOW IN    Anywhere                  
[ 6] Anywhere                   DENY IN     203.0.113.0/24            
[ 7] 23/tcp                     DENY IN     Anywhere                  
[ 8] 139/tcp                    DENY IN     Anywhere                  
[ 9] 445/tcp                    DENY IN     Anywhere                  
[10] 22/tcp (v6)                LIMIT IN    Anywhere (v6)             
[11] 80/tcp (v6)                ALLOW IN    Anywhere (v6)             
[12] 443/tcp (v6)               ALLOW IN    Anywhere (v6)             
[13] 23/tcp (v6)                DENY IN     Anywhere (v6)             
[14] 139/tcp (v6)               DENY IN     Anywhere (v6)             
[15] 445/tcp (v6)               DENY IN     Anywhere (v6)             

[+] UFW configuration complete.
