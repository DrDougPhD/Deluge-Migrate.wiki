On this page, I'll explain the process of migrating Deluge from one system to another.
This process is helpful if you are moving between seedboxes, personal servers, or if you simply want to restructure your file system without triggering a massive re-download of your active torrents.

Before beginning, it is assumed that the version of Deluge running on the new server is the same as that running on the old server. This might not be necessary - i.e. configuration files or state files are compatible between certain versions - but as of now the steps in this tutorial have not been conducted tested through the use case where one is migrating between versions.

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

### Step 2: Transferring the Deluge State to your New Server

### Step 3: Porting your Configuration to your New Server

In order for Deluge to work the same way as it did on your old server, you will need to port your previous configuration onto the new server's factory-default configuration files. This is useful if, for instance, you use a thin client on a different computer and do not want to mess around with changing passwords.


## Directory Restructuring

Work in progress.