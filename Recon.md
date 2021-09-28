Welcome to the CEH wiki!

# 1. Recon

## 1.1 Network:
nmap

1.2 email 
## Email Harvesting with Metasploit 

msf> use auxiliary/gather/search_email_collector

msf use auxiliary(gather/search_email_collector) > show options

msf use auxiliary(gather/search_email_collector) > set DOMAIN abc.com

msf use auxiliary(gather/search_email_collector) > set OUTFILE email.txt

msf use auxiliary(gather/search_email_collector) > exploit 
