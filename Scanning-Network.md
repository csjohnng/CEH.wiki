# nmap
nmap -Pn IP  //bypass ICMP

nmap -sC -sV -oA nmap/nmap.txt -vvv 10.10.10.1

nmap -sC -sV -sT -oA nmap/nmap.txt -vvv 10.10.10.1

nmap -sV -vv --script vuln TARGET_IP

# Scan Network
nmap -sP 192.168.68.0/24

# Scan host 
## ARP ping scan
nmap -sn -PR  IP_Address    
## UDP ARP ping scan 
nmap -sn -PU  IP_Address  
## ICMP ECHO
nmap -sn -PE  IP_Address  
## IP Procotol ping 
nmap -sn -PO IP_Address  

# Port Scan
## Top 1000 Ports
nmap -sV -sC -oA nmap 10.10.10.X  
## UDP Ports 
sudo nmap -sU -sV -A -T4 -v -oN udp.txt IP_Address

nmap -sC -sV -v -oN nmap.txt IP_Address

Following can use in conjunction with -Pn
nmap -sS IP //Sync/Stealth scan
nmap -sX IP //Xmas scan
nmap -sN IP //Null Scan
nmap -sF IP //FIN Scan
masscan -e tun0 -p1-65535 -rate=1000 IP_Address






