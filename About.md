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



Tool #2: the 'prm' command
This script is basically orbiting the 'stat' command. The script shows files and folders permission on 'octal number' format.

You can use it by simply typing 'prm' followed by the path to the file/directory. Typing 'prm -h' adds hidden files/folders that starts with '.' on the results. And 'prm -x' shall include the owner of the file/folder in the result. If you do not include a path to file/folder the script will be executed on your current working directory.

    sample syntax is as follows:

    prm /path/to/dirorfile
    prm -h /path/to/dir
    prm -x /path/to/dirorfile
        


Tool #3: the 'fprm' command

Fix permissions of files and folders

This script is based on the following blog: 
https://odd.blog/2013/11/05/fix-file-644-directory-775-permissions-linux-easily/

$1 = directory permission 
     if blank, default value: 755 
     use 'x' to prevent the script from modifying directory permissions
	 
$2 = file permission
     if blank, default value: 644, 
     use x to to prevent the script from modifying file permissions.
	 
$3 = recursive switch
     if 'r' is added as 3rd parameter the script will do a recursive file and dir perm fix on the current dir, 
     if a valid directtory is used as 3rd parameter, the script will update permissions on that directory.
     if left blank the script will do a non-recursive file and dir perm fix on the current dir




Tool #4: the 'c' command 
Ultimate clear screen ;)



Tool #5: the 'd' command 
A shortcut/alias for the 'dig' command (Use it as you use the actual dig command).




Tool #6: the 'ws' command 
A shortcut/alias for the  'whois' command (Use it as you use the actual whois command).




Tool #7: the 'h' command 
A shortcut/alias for the  'host' command (Use it as you use the actual host  command).




Tool #8: the 'p' command 
A shortcut/alias for the  'ping' command(Use it as you use the actual ping  command).

====================================
