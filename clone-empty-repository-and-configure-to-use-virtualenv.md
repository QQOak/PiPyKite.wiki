## Clone the PiPyKite repository

In the projects folder, clone the PiPyKite git repository from github

    ~ $ git clone https://github.com/QQOak/PiPyKite.git
    Cloning into 'PiPyKite'...
    warning: You appear to have cloned an empty repository.
    Checking connectivity... done.


## Create a virtualenv for this repository

    ~ $ mkvirtualenv PiPyKite
    Running virtualenv with interpreter /user/bin/python3
    Using base prefix '/usr'
    New python executable in /home/pi/.virtualenvs/PiPyKite/bin/python3
    Also creating executable in /home/pi/.virtualenvs/PiPyKite/bin/python
    Installing setupttools, pip, wheel...done.
    virtualenvwrapper.user_scripts creating /home/pi./virtualenvs/PiPyKite/bin/predeactivate
    virtualenvwrapper.user_scripts creating /home/pi./virtualenvs/PiPyKite/bin/postdeactivate
    virtualenvwrapper.user_scripts creating /home/pi./virtualenvs/PiPyKite/bin/preactivate
    virtualenvwrapper.user_scripts creating /home/pi./virtualenvs/PiPyKite/bin/postactivate
    virtualenvwrapper.user_scripts creating /home/pi./virtualenvs/PiPyKite/bin/get_env_details

command prompt should now show that we've not only created PiPyKite but have also activated it by having (PiPyKite) in front of it.

Test that we've got the correct version of python...

    (PiPyKite) ~ $ python3 --version
    Python 3.4.2

    (PiPyKite) ~ $ python --version
    Python 3.4.2




**if the python version displays a non-3 version eg (2.7.9)**

Check that you've updated the $VIRTUALENV_PYTHON environmental variable in your ~/.profile file.

remove this virtual environment using

    rmvirtualenv PiPyKite

and try again.


## Set the project folder

When we create a virtualenv entry for an existing folder, it does not move you into that folder by default.  To establish this link, first of all **workon** the project...

    ~ $ workon PiPyKite
    (PiPyKite) ~ $

navigate to the folder containing the project and then use the **setvirtualenvproject** command to establish this link

    (PiPyKite) ~ $ cd ~/Projects/PiPyKite
    (PiPyKite) ~ $ setvirtualenvproject
    Settings project for PiPyKite to /home/pi/Projects/PiPyKite

you can test this by deactivating the project (**deactivate**), navigating to another folder and then issuing the **workon** command to make sure it moves us to the correct project folder.

Check current location and then deactivate

    (PiPyKite) ~ $ pwd
    /home/pi/Projects/PiPyKite
    (PiPyKite) ~ $ deactivate
    ~ $

Move to another folder (in this example, home)

    ~ $ cd ~
    ~ $ pwd
    /home/pi

Issue to the **workon** command

    ~$ workon PiPyKite
    (PiPyKite) ~ $ pwd
    /home/pi/Projects/PiPyKite