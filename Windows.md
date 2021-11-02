# Nmap SMB
nmap -p 445 --script=smb-enum-shares.nse,smb-enum-users.nse 10.10.227.110

# Nmap nfs
nmap -p 111 --script=nfs-ls,nfs-statfs,nfs-showmount 10.10.227.110

smbclient -L //ip/
smbget -R smb://10.10.227.110/anonymous
