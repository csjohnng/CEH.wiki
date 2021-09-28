nmap

# ARP ping scan
nmap -sn -PR <Target IP Address>       #ARP
nmap -sn -PU <Target IP Address>       #UDP ping scan


nmap -p -sV -sC -oA nmap 10.10.10.X    #Top 1000 Ports

sudo nmap -sU -sV -A -T4 -v -oN udp.txt <IP>

nmap -sC -sV -v -oN nmap.txt <IP> 

masscan -e tun0 -p1-65535 -rate=1000 <IP>

