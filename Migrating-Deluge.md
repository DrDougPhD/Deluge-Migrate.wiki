On this page, I'll explain the process of migrating Deluge from one system to another.
This process is helpful if you are moving between seedboxes, personal servers, or if you simply want to restructure your file system without triggering a massive re-download of your active torrents.

The tutorial follows these steps:

1. Archiving your Old Server's Deluge State


## Migration from Old Server to New Server

### Step 1: Archive your Old Server's Deluge State

#### Locating your Old Server's Deluge State

*Work in progress.*

If you don't know where your Deluge state is stored on your old server, you can enter the command below as the root user (or prepend the command with sudo) to scour your entire file system to locate it.

    root@oldserver:~# grep -rnw / -e 'somestring' # locate your old server's Deluge state files

Once you've located the directory in which the old server's Deluge state files reside, compress all of the files in the directory into a tarball.

Let's assume they are stored in '/home/user/.config/deluge/'.

    root@oldserver:~# cd /home/user/.config/deluge/
    root@oldserver:/home/user/.config/deluge/# tar cvvzf deluge-state-files.bak.tar.gz ./


## Directory Restructuring

Work in progress.