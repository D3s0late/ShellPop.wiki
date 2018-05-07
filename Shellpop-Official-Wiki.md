## We would like to introduce the Shellpop Wiki, to help newcomers better understand the functionality of this awesome tool!
## Installation & Supported Commands

### Installation 
**`git clone https://github.com/0x00-0x00/ShellPop.git`**
* If you have any missing dependencies, you can run the this command;

**`pip install -r requirements.txt`**
* To install on system, run the setup.py script with the argument **install**;

**`python setup.py install`**

### Help
list all the options for shellpop and usage;

**`shellpop --help`**

<pre>usage: shellpop [-h] [-l] [-H HOST] [-P PORT] [--number NUMBER]
                [--shell SHELL] [--reverse] [--bind] [--xor] [--base64]
                [--urlencode] [--handler] [--stager STAGER]
                [--http-port HTTP_PORT] [--clip]

Options:
  -h, --help            show this help message and exit
  -l, --list            List of available shells
  -H HOST, --host HOST  IP to be used in connectback (reverse) shells.
  -P PORT, --port PORT  Port to be used in reverse/bind shell code.
  --number NUMBER       Shell code index number
  --shell SHELL         Terminal shell to be used when decoding some encoding
                        scheme.
  --handler             Use handler, if possible.

Shell Types:
  --reverse             Victim communicates back to the attacking machine.
  --bind                Open up a listener on the victim machine.

Encoders Options:
  --xor                 Enable XOR obfuscation
  --base64              Encode command in base64.
  --urlencode           Encode the command in URL encoding.

Staging Options:
  --stager STAGER       Use staging for shells
  --http-port HTTP_PORT
                        HTTP staging port to be used

Miscellaneous:
  --clip                Copy payload to your clipboard automatically.

Pop shells like a master. For more help
visit:https://github.com/0x00-0x00/ShellPop
</pre>
### List
List all available payloads that shellpop supports;

**`shellpop --list`**
<pre><font color="#FCE94F">shellpop</font> v0.35
<font color="#FCE94F">Contributors</font>: @zc00l,@touhidshaikh,@lowfuel

[<font color="#729FCF">+</font>] <b>Bind shells</b>:

  1. Python <font color="#FCE94F">TCP</font> +pty
  2. Python <font color="#729FCF">UDP</font>
  3. Perl <font color="#FCE94F">TCP</font>
  4. Perl <font color="#729FCF">UDP</font>
  5. PHP <font color="#FCE94F">TCP</font>
  6. PHP <font color="#729FCF">UDP</font>
  7. Ruby <font color="#FCE94F">TCP</font>
  8. Ruby <font color="#729FCF">UDP</font>
  9. Netcat (OpenBSD) <font color="#FCE94F">TCP</font>
 10. Netcat+coproc (OpenBSD) <font color="#729FCF">UDP</font>
 11. Netcat (Traditional) <font color="#FCE94F">TCP</font>
 12. AWK <font color="#FCE94F">TCP</font>
 13. socat <font color="#729FCF">UDP</font>
 14. Windows Powershell <font color="#FCE94F">TCP</font>


[<font color="#729FCF">+</font>] <b>Reverse shells</b>:

  1. Python <font color="#FCE94F">TCP</font> +pty
  2. Python <font color="#729FCF">UDP</font>
  3. PHP <font color="#FCE94F">TCP</font>
  4. Ruby <font color="#FCE94F">TCP</font>
  5. Perl <font color="#FCE94F">TCP</font> 01
  6. Perl <font color="#FCE94F">TCP</font> 02
  7. Perl <font color="#729FCF">UDP</font> [nc -lkvup PORT]
  8. Bash <font color="#FCE94F">TCP</font>
  9. Windows Powershell <font color="#FCE94F">TCP</font>
 10. TCLsh <font color="#FCE94F">TCP</font>
 11. Ncat <font color="#FCE94F">TCP</font>
 12. Netcat (Traditional) <font color="#729FCF">UDP</font>
 13. Netcat (Traditional) <font color="#FCE94F">TCP</font>
 14. Netcat (OpenBSD) mkfifo <font color="#FCE94F">TCP</font>
 15. Netcat (OpenBSD) mknod <font color="#FCE94F">TCP</font>
 16. Telnet mkfifo <font color="#FCE94F">TCP</font>
 17. Telnet mknod <font color="#FCE94F">TCP</font>
 18. socat <font color="#FCE94F">TCP</font>
 19. awk <font color="#FCE94F">TCP</font>
 20. awk <font color="#729FCF">UDP</font>
 21. Windows Ncat <font color="#FCE94F">TCP</font> - x64
 22. Windows Powershell Shellcode-Injection a.k.a BloodSeeker <font color="#FCE94F">TCP</font> - x64
</pre>






 
