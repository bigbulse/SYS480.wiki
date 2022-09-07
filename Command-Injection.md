### Description
Command injection is an attack in which the goal is execution of arbitrary commands on the host operating system via a vulnerable application. Command injection attacks are possible when an application passes unsafe user supplied data (forms, cookies, HTTP headers etc.) to a system shell.
https://owasp.org/www-community/attacks/Command_Injection#:~:text=Command%20injection%20is%20an%20attack,.)%20to%20a%20system%20shell.

### Example 
In this example, insecure web design allows for command injection using `;`.  The `;` is in essence a command separator.

<img width="428" alt="image" src="https://user-images.githubusercontent.com/59936853/188977632-ed80b7ee-f890-44bc-bff9-ceb17c33e36b.png">

### Shellshock
https://www.exploit-db.com/exploits/34900

