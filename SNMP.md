# SNMPv3 Enumeration Tools
     apt-get install snmp-mibs-downloader download-mibs. 
     echo "" > /etc/snmp/snmp.conf

## Idenitfy SNMPv3 servers with nmap:
     nmap -sV -p 161 --script=snmp-info TARGET-SUBNET

## snmpwalk wrapper script helps automate the username enumeration process for SNMPv3:
     apt-get install snmp snmp-mibs-downloader. 
     wget https://raw.githubusercontent.com/raesene/TestingScripts/master/snmpv3enum.rb. 

     snmpcheck -t 192.168.1.X -c public
     snmpwalk -c public -v1 192.168.1.X 1| grep hrSWRunName|cut -d* * -f
     snmpenum -t 192.168.1.X
     onesixtyone -c names -I hosts
