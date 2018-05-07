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

 
