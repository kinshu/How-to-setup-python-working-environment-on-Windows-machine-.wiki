Welcome to the How-to-setup-python-working-environment-on-Windows-machine- wiki!

Hi Guys this is a short how to steps on installing Ubuntu, python, pip, virtualenv, and virtualwrapper on a windows 7 machine using virtualbox.  This how to guide might be helpful for those who want to use this tutorial but don’t have a mac machine. 
Thanks  


**Step 1:** setup a virtual box on your windows machine and then add a Ubuntu environment in that. If you don't know how to do this please fallow this instruction they have done a really good job in explaining it. 
[ http://www.wikihow.com/Install-Ubuntu-on-VirtualBox]( http://www.wikihow.com/Install-Ubuntu-on-VirtualBox)

**Step 2** Once you are done with you installation; you will have Ubuntu Linux environment on you machine. Ubuntu comes with python 2.x.x installed and it's won package management "apt-get"so you don't have to install homebrew. 

**Step 3:** Now to install pip you will type 
> "$ sudo apt-get install pip" in your terminal window and this will install pip for you. 

**Step 4:** To install virtualenv and virtualenvwrapper you will type following commands in your terminal. 
> "$ sudo pip install virtualenv " this will install virtualenv
> "$ sudo pip install virtualenvwrapper" this will install virtualenvwrapper on you machine, 

When installation is done, input configuration for virtualenvwrapper.
type the following command 

> $ nano ~/.bashrc

go to the end of the file and add the following line of script 

> if [ -f /usr/local/bin/virtualenvwrapper.sh ]; then
>     export WORKON_HOME=$HOME/.virtualenvs
>     source /usr/local/bin/virtualenvwrapper.sh
> fi
           
After that 

> To save and exit, hit Ctrl-X and then type 'Y' + Return.

after you saved your file to enable the bashrc type this in terminal 

> $ source ~/.bashrc

then close the terminal and reopen it and you are done. 

Now you you can follow the tutorial and start building your virtualenv. 

Few of you virtualenvrapper utility command 

> $ workon  will give you the list of your virtualenv
> $ workin ur_Virtualenv_Name will activate ur_Virtualenv_Name environment 
> $ deactivate  ur_Virtualenv_Name  will deactivate your  ur_Virtualenv_Name
> $ rmvirtualenv  ur_Virtualenv_Name will  delete your  ur_Virtualenv_Name
> $ which virtualenv will give you the path of you virtualenv. you can use "which" for any file 
> $ pip freeze > [file name.ext] is a really good command it will create a list of all the packages currently installed in your virtualenv 
> and you can use pip install -r [file name.ext] to duplicate your virtualenv. you ca also append your .ext file to add extra packages.