# Password Bruteforce Hydra
## Hydra
protocols: Asterisk, AFP, Cisco AAA, Cisco auth, Cisco enable, CVS, Firebird, FTP,  HTTP-FORM-GET, HTTP-FORM-POST, HTTP-GET, HTTP-HEAD, HTTP-POST, HTTP-PROXY, HTTPS-FORM-GET, HTTPS-FORM-POST, HTTPS-GET, HTTPS-HEAD, HTTPS-POST, HTTP-Proxy, ICQ, IMAP, IRC, LDAP, MS-SQL, MYSQL, NCP, NNTP, Oracle Listener, Oracle SID, Oracle, PC-Anywhere, PCNFS, POP3, POSTGRES, RDP, Rexec, Rlogin, Rsh, RTSP, SAP/R3, SIP, SMB, SMTP, SMTP Enum, SNMP v1+v2+v3, SOCKS5, SSH (v1 and v2), SSHKEY, Subversion, Teamspeak (TS2), Telnet, VMware-Auth, VNC and XMPP.
    export MACHINE_IP=10.10.10.10
    hydra -l user -P passlist.txt ftp://$MACHINE_IP
    hydra -l <username> -P <full path to pass> $MACHINE_IP -t 4 ssh

### Post Web Form
    hydra -l <username> -P <wordlist> $MACHINE_IP http-post-form "/base_url:username=^USER^&password=^PASS^:F=incorrect" -V
    hydra -L <usernamelist> -P <wordlist> $MACHINE_IP http-post-form "/base_url:username=^USER^&password=^PASS^:F=incorrect" -V

# identify hash
   hash-identifier

## John the ripper
     john --wordlist=/path_to_wordlist hash.txt

## hash cat m hashmode a attackmode 
     mascot -m 1100 -a 0 hashfile.txt dictionary
 

# Directory Brucerforce
## FUFF
     ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt  -u http://10.10.218.53/FUZZ
### Fuff DNS
     ffuf -w /usr/share/wordlists/SecLists/Discovery/DNS/namelist.txt -H "Host: FUZZ.acmeitsupport.thm" -u http://10.10.67.7 -fs {size}

## Dird
     dirb http://10.10.218.53/ /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt

## GoBuster
### dir enum
    gobuster dir --url http://10.10.218.53/ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x ".txt,.html,.asp,.php" -t 100 -o result.txt
### Fuzz the value of a parameter
    gobuster fuzz --url [https://example.com/?parameter=FUZZ] --wordlist [path/to/file]
### Fuzz the name of a parameter
    gobuster fuzz --url [https://example.com/?FUZZ=value] --wordlist [path/to/file]

## dirsearch
    dirsearch -u 10.10.10.10 -E -x 400,500 -r -t 100

