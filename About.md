Basically this repo is an "SSH Auto Login for Kitty with a bit of extra seasoning!"

The cmd script on this repo will log you in on your Linux host automatically via ssh with Kitty.

If you search the internet, ssh auto login can be accomplished in a lot of ways, lets just say this my ... take on the matter.




Note: 

-Storing your password as plain text on a file which can be accessed and read easily is not secure, but if you don't mind, here you go.

-Setting deployzyxtools to 'yes' will deploy tools on your host's /tmp directory. Usage and description about the tools are as follows:

Tool #1: the 'z' command 
This is a special domain check tool, the tool is basically the command line version of the 'dip.zyx' script from my other repo https://github.com/zyxrhythm/zyxw.

        to perform a simple domain check you the syntax is as follows:
        z thedomain.tld

        for full domain check:
        z thedomain.tld -f

Tool #2: the 'perm' command 
perm  = show the file permissions on 'octal number' format
        simply type perm and hit enter
        or add '-h' or '-x' as parameter then specify the directory

d     = is a shortcut/alias for the 'dig' command
        (Use it as you use the actual dig command)

ws    = is a shortcut/alias for the  'whois' command
       (Use it as you use the actual whois command)

h     = is a shortcut/alias for the  'host' command
       (Use it as you use the actual host  command)

p     = is a shortcut/alias for the  'ping' command
        (Use it as you use the actual ping  command)

c     = ultimate clear screen

======================================================================
