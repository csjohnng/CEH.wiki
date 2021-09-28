nmap

ARP ping scan
nmap -sn -PR <Target IP Address> 



nmap -p -sV -sC -oA nmap 10.10.10.X    #Top 1000 Ports
nmap -sC -sV -v -oN nmap.txt <IP> 
masscan -e tun0 -p1-65535 -rate=1000 <IP>
Sudo nmap -sU -sV -A -T4 -v -oN udp.txt <IP>
