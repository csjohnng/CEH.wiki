
# Nmap nfs
nmap -p 111 --script=nfs-ls,nfs-statfs,nfs-showmount 10.10.227.110

showmount -e IP