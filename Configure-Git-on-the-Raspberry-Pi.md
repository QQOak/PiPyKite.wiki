See what is currently in the git global configuration

    ~ $ git config --global --list
    fatal: unable to read config file '/home/pi/.gitconfig': No such file or directory

No configuration has been added

Add details to git so we don't have to enter them each time we commit

    ~ $ git config --global user.name "Mark Oakley"
    ~ $ git config --global user.email "xxx@xxx.xxx"


Check that the configuration is correct

    ~ $ git config --global --list
    user.name=Mark Oakley
    user.email=xxx@xxx.xxx