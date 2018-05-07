## We would like to introduce the Shellpop Wiki, to help newcomers better understand the functionality of this awesome tool!
## Installation & Supported Commands

### Installation 
`git clone https://github.com/0x00-0x00/ShellPop.git`
* If you have any missing dependencies, you can run the this command;

`pip install -r requirements.txt`
* To install on system, run the setup.py script with the argument **install**;

`python setup.py install`

### Help
list all the options for shellpop and usage;

`shellpop --help`

***
> usage: shellpop [-h] [-l] [-H HOST] [-P PORT] [--number NUMBER]                             
>                 [--shell SHELL] [--reverse] [--bind] [--xor] [--base64]            
>                 [--urlencode] [--handler] [--stager STAGER]          
>                 [--http-port HTTP_PORT] [--clip]        

> Options:           
>   -h, --help            show this help message and exit         
>   -l, --list            List of available shells        
>   -H HOST, --host HOST  IP to be used in connectback (reverse) shells.          
>   -P PORT, --port PORT  Port to be used in reverse/bind shell code.         
>   --number NUMBER       Shell code index number           
>   --shell SHELL         Terminal shell to be used when decoding some encoding               
>                         scheme.                 
>   --handler             Use handler, if possible.                

> Shell Types:              
>   --reverse             Victim communicates back to the attacking machine.              
>   --bind                Open up a listener on the victim machine.            

> Encoders Options:              
>   --xor                 Enable XOR obfuscation            
>   --base64              Encode command in base64.          
>   --urlencode           Encode the command in URL encoding.            

> Staging Options:          
>   --stager STAGER       Use staging for shells           
>   --http-port HTTP_PORT                 
>                         HTTP staging port to be used                

> Miscellaneous:              
>   --clip                Copy payload to your clipboard automatically.            

> Pop shells like a master. For more help                  
> visit:https://github.com/0x00-0x00/ShellPop                 

***


### List
List all available payloads that shellpop supports;

`shellpop --list`

***
shellpop v0.35

Contributors: @zc00l,@touhidshaikh,@lowfuel

[+] Bind shells:

  1. Python TCP +pty    
  2. Python UDP   
  3. Perl TCP 
  4. Perl UDP 
  5. PHP TCP 
  6. PHP UDP 
  7. Ruby TCP 
  8. Ruby UDP 
  9. Netcat (OpenBSD) TCP 
 10. Netcat+coproc (OpenBSD) UDP 
 11. Netcat (Traditional) TCP 
 12. AWK TCP 
 13. socat UDP 
 14. Windows Powershell TCP 
 
 
[+] Reverse shells: 
 
  1. Python TCP +pty 
  2. Python UDP 
  3. PHP TCP 
  4. Ruby TCP 
  5. Perl TCP 01 
  6. Perl TCP 02 
  7. Perl UDP [nc -lkvup PORT] 
  8. Bash TCP 
  9. Windows Powershell TCP 
 10. TCLsh TCP 
 11. Ncat TCP 
 12. Netcat (Traditional) UDP 
 13. Netcat (Traditional) TCP 
 14. Netcat (OpenBSD) mkfifo TCP 
 15. Netcat (OpenBSD) mknod TCP 
 16. Telnet mkfifo TCP 
 17. Telnet mknod TCP 
 18. socat TCP 
 19. awk TCP  
 20. awk UDP 
 21. Windows Ncat TCP - x64 
 22. Windows Powershell Shellcode-Injection a.k.a BloodSeeker TCP - x64 

***




 
