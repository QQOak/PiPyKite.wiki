## Prepare the virtualenv configuration

create a .virtualenvs folder in the users home directory

    cd ~
    mkdir .virtualenvs

create a Projects folder

    mkdir Projects
    cd Projects






### Virtual Env

    ~ $ virtualenv --version
    bash: virtualenv: command not found

Indicating that virtualenv is not installed.

**Use pip to install virtualenv**

    ~$ sudo pip install virtualenv

    Downloading/unpacking virtualenv
      Downloading virtualenv-15.1.0-py2.p3-none-any.wh1 (1.8MB): 1.8MB downloaded
    Installing collected packages: virtualenv
    Successfully installed virtualenv
    Cleaning up...

verify we're happy with the installation

    ~ $ virtualenv --version
    15.1.0


### Virtualenvwrapper

    ~ $ virtualenvwrapper
    bash: virtualenvwrapper: command not found

not installed.  Install at the system wide level

    ~ $ sudo pip install virtualenvwrapper
    Downloading/unpacking virtualenvwrapper
    Downloading virtualenvwrapper-4.7.2.tag.gz (90kB): 90kB downloaded
      ...
      ...
    Successfully installed virtualenvwrapper virtualenv-clone stevedore six pbr
    Cleaning up...



Configure the profile so that we're able to use virtualenvwrapper

add the following to  ~/.bashrc as follows

start nano with the following command

    ~ $ nano ~/.bashrc

The following lines enable virtualenvwrapper

    export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
    source /usr/local/bin/virtualenvwrapper.sh

the following line sets the location of the projects folder

    export PROJECT_HOME="$HOME/Projects"

the following line sets the default python version to python3

    export VIRTUALENV_PYTHON=/usr/bin/python3


reload the profile:

    ~ $ source ~/.bashrc


**Test to make sure that virtualenvwrapper is configured correctly**

Check the $PROJECT_HOME environmental variable is correct

    ~ $ echo $PROJECT_HOME
    /home/pi/Projects

shows the correct path.  To further test, try and change to the directory in that variable

    ~ $ cd $PROJECT_HOME
    ~ $ pwd
    /home/pi/Projects

Test succeeded if the directory was changed successfully.

