## We would like to introduce the Shellpop Wiki, to help newcomers better understand the functionality of this awesome tool!
## Supported Commands

### Help
list all the options for shellpop.

`root@kali:~/Downloads/ShellPop# shellpop --help`

`usage: shellpop [-h] [-l] [-H HOST] [-P PORT] [--number NUMBER]`
                `[--shell SHELL] [--reverse] [--bind] [--xor] [--base64]`
                `[--urlencode] [--handler] [--stager STAGER]`
                `[--http-port HTTP_PORT] [--clip]`
### List
list all payloads that shellpop can generate.

`root@kali:~/Downloads/ShellPop# shellpop --list`
`shellpop v0.35`
`Contributors: @zc00l,@touhidshaikh,@lowfuel`

`[+] Bind shells:`

  `1. Python TCP +pty`
  `2. Python UDP`
  `3. Perl TCP`
  `4. Perl UDP`
  `5. PHP TCP`
  `6. PHP UDP`
  `7. Ruby TCP`
  `8. Ruby UDP`
  `9. Netcat (OpenBSD) TCP`
 `10. Netcat+coproc (OpenBSD) UDP`
 `11. Netcat (Traditional) TCP`
 `12. AWK TCP`
 `13. socat UDP`
 `14. Windows Powershell TCP`


`[+] Reverse shells:`

  `1. Python TCP +pty`
  `2. Python UDP`
  `3. PHP TCP`
  `4. Ruby TCP`
  `5. Perl TCP 01`
  `6. Perl TCP 02`
  `7. Perl UDP [nc -lkvup PORT]`
  `8. Bash TCP`
  `9. Windows Powershell TCP`
 `10. TCLsh TCP`
 `11. Ncat TCP`
 `12. Netcat (Traditional) UDP`
 `13. Netcat (Traditional) TCP`
 `14. Netcat (OpenBSD) mkfifo TCP`
 `15. Netcat (OpenBSD) mknod TCP`
 `16. Telnet mkfifo TCP`
 `17. Telnet mknod TCP`
 `18. socat TCP`
 `19. awk TCP`
 `20. awk UDP`
 `21. Windows Ncat TCP - x64`
 `22. Windows Powershell Shellcode-Injection a.k.a BloodSeeker TCP - x64`


