Basically this repo is an "SSH Auto Login for Kitty with a bit of extra seasoning!"

The cmd script on this repo will log you in on your Linux host automatically via ssh with Kitty.

If you search the internet, ssh auto login can be accomplished in a lot of ways, lets just say this my ... take on the matter.




PS: 

-Storing your password as plain text on a file which can be accessed and can be read easily is NOT SECURE, but if you don't mind, here you go.

-Setting deployzyxtools to 'yes' will deploy/update tools on your host's /tmp directory. Usage and description about the tools are as follows:

Tool #1: the 'z' command 
This is a special domain check tool, the tool is basically the command line version of the 'dip.zyx' script from my other repo https://github.com/zyxrhythm/zyxw.

        To perform a simple domain check, the syntax is as follows:

        z github.com

        For full domain check:

        z github.com -f



Tool #2: the 'perm' command 
This command is basically a script orbiting the command " stat -c "%x %x" ". The command shows files and folders permission on 'octal number' format. 

You can use it by simply typing 'perm' followed by the path to the file/directory. Typing 'perm -h' adds hidden files/folders that starts with '.' on the results. And 'perm -x' shall include the owner of the file/folder in the result. If you do not include a path to file/folder the command will be executed on your current working directory.
        
        sample syntax is as follows:

        perm /path/to/dirorfile
        perm -h /path/to/dir
        perm -x /path/to/dirorfile
        


Tool #3: the 'c' command 
c     = ultimate clear screen


Tool #4: the 'd' command 
A shortcut/alias for the 'dig' command (Use it as you use the actual dig command).




Tool #5: the 'ws' command 
A shortcut/alias for the  'whois' command (Use it as you use the actual whois command).




Tool #6: the 'h' command 
A shortcut/alias for the  'host' command (Use it as you use the actual host  command).




Tool #7: the 'p' command 
A shortcut/alias for the  'ping' command(Use it as you use the actual ping  command).

======================================================================
