
    wpscan  --url http://10.10.10.16:8080/wp --enumerate p    <- plugin
    wpscan  --url http://10.10.10.16:8080/wp --enumerate vp   <- Emulating vulnerability plugin
    wpscan  --url http://10.10.10.16:8080/wp --enumerate vt

    wpscan  --url http://10.10.10.16:8080/wp --enumerate u    <- Emulating users
    wpscan  --url http://10.10.10.16:8080/wp --wordlist wordlist.txt --threads 50        <--- Bruteforce using wordlist
    wpscan –api-token <API Token> --url http://10.10.10.16:8080/wp --plugins-detection aggressive --enumerate vp
   


# scan 
    wpscan --url http://internal.thm/blog –enumerate vp,u    