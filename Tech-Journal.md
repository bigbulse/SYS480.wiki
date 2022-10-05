## Boromir
### Foothold
1. thecartpress privilege escaltion https://www.exploit-db.com/exploits/50378
2. ssh password -> wp-term
3. `auxiliary/scanner/ssh/ssh_login` -> `post/multi/manage/shell_to_meterpreter`
4. run autoroute -s ip -> background
5. add route 10.0.6.51 255.255.255.0 session-id
6. `use auxiliary/scanner/portscan/tcp` 
7. `use auxiliary/scanner/ssh/ssh_version`
8. `use auxiliary/scanner/http/http_version`
9. ssh into box -> curl http://10.0.6.51/
10. wget http://10.0.6.51/websvn/
11. check version -> https://www.exploit-db.com/exploits/50042
12. Edit script to use Boromir .6 ip
13. start nc on boromir -> run script against http://10.0.6.51/websvn/
14. achieve reverse shell
15. cat /etc/svn-auth-users
16. throw hash into hashcat
17 ssh as boromir
18. su root