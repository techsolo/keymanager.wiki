Hi,

I created this project to facilitate the move to key based authentication for my customers. In the setup as I use it there is a dedicated VM/container that is fully encrypted and has access through SSH on all servers that it needs to manage. The dedicated machine acts as a GIT repository with a hook script that runs the actual keymanager script to deploy the keys. The GIT repository contains 4 files. 

access
   # this is a comma separated access list
   # a colon is used to separate the values like this
   # alias of users or a user COLON alias of servers or a server COLON user_on_server1
   # multiple users servers or server_users and aliases are possible as long a they are
   # separated by commas
   # To disable access for a certain user to a specific server
   # replace the username with the word "disabled" 
   # disabled COLON <server> COLON <user_on_server>

aliases
   # this file defines aliases aka groups
   # you can make groups of users, machines and aliases
   #
   # 

keys
   # this is the key that needs to be added to the {generic_admin}.auth file of every newly added machine
   # never remove this key and never alter this key
   # if ever necessary this key has to be altered in the config.php and
   # pushed to every machine before being changed in the .ssh/ folder of the git user on keymanager
   #
   keymanager_git,ssh-rsa,{keymanager_key}
   # Do not remove the following line as it is required to disable access
   disabled,ssh-rsa,XXXXXXXXXXXXXXXXXXX
   # users
   #

nondefaulthosts
   # This file is used to make the keymanager use a special command for a host
   # ex. default_2201 is the default rsync command but using port 2201 instead of 22 to connect to the destination host
   # commands need to be defined in /home/git/scripts/config.php, please be careful since there is no version control for these files!