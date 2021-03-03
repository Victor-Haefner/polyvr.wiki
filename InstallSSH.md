On Ubuntu you can simply install a system package.

On Windows 10 we recommend:
* Go to Apps > Apps and Features > Manage Optional Features
* Select 'Add a feature' and install 'OpenSSH Server'
* Go back and wait for it to install, then check if its there

For the following start a command promp (cmd) **in Admin mode**

To check if the SSH server is running type:
* net start | findstr -i ssh

If it is not running type:
* net start "OpenSSH SSH Server"