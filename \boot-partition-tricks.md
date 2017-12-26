Welcome to the Ubuntu wiki!

Recently I faced the "no space on \boot partition" error when I try to install MySQL on Ubuntu 16. I run df command and found /boot 995 full, I run ls /boot and found there are many old kernel files there, I remember that it prompts if you want to run "apt-get autoremove" command to remove old kernel files when run "sudo apt-get update". 

The resolution is to run "apt-get autoremove" command, it will remove old kernel files, it saves me a lot of time to resize the /boot partition.

https://askubuntu.com/questions/280211/how-do-i-resize-my-boot-partition
