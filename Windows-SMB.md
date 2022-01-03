# Nmap SMB
## Enumerate SMB Users and Shares
nmap -p 445 --script=smb-enum-shares.nse,smb-enum-users.nse 10.10.227.110

### Enumerate SMB Users
nmap -sU -sS --script=smb-enum-users -p U:137,T:139 192.168.11.200-254
python /usr/share/doc/python-impacket-doc/examples/samrdump.py 192.168.XXX.XXX

### Enumerate SMB Shares
nmap -T4 -v -oA shares --script smb-enum-shares --script-args smbuser=username,smbpass=password -p445 192.168.1.0/24

## Fingerprint SMB Version
smbclient -L //ip/
Getting the directory
smbget -R smb://10.10.227.110/anonymous


## Impact
[impacket](https://github.com/SecureAuthCorp/impacket)

[AD enum](https://book.hacktricks.xyz/windows/active-directory-methodology)

