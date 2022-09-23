## Boromir
### Foothold
1. thecartpress privilege escaltion https://www.exploit-db.com/exploits/50378
2. ssh password -> wp-term
3. metasploit ssh -> shell to meterpreter
4. run autoroute -s ip -> background
5. add route 10.0.6.51 255.255.255.0 session-id
6. `use auxiliary/scanner/portscan/tcp` 
7. `use auxiliary/scanner/ssh/ssh_version`
8. `use auxiliary/scanner/http/http_version`