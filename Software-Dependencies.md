## System-wide Dependencies ##

* python3
* pip3
* virtualenv


## Project Dependencies ##
* picamera
* flask





# System-wide Dependencies

### Python 3

    ~ $ python3 --version

    python 3.4.2

**Confirmed Python 3 installed**





### Pip (for python 3)

    ~ $ pip3

    Usage:
      pip <command> [options]
    
    Commands:
      ...

**confirmed that pip3 is installed**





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