On this page, I'll explain the process of migrating Deluge from one system to another.
This process is helpful if you are moving between seedboxes, personal servers, or if you simply want to restructure your file system without triggering a massive re-download of your active torrents.

Before beginning, it is assumed that the version of Deluge running on the new server is the same as that running on the old server. This might not be necessary - i.e. configuration files or state files are compatible between certain versions - but as of now the steps in this tutorial have not been conducted tested through the use case where one is migrating between versions.

The tutorial follows these steps:

# 1. Archiving your Old Server's Deluge State

The first thing you want to do is to log into your old server's Deluge instance, and pause all of your torrents.
This is an important safety measure in case this process messes up.
If you do not, you might face your downloaded files being overwritten from the beginning, and that's no bueno.

The second thing is to make the copied files read-only.
This is another safety measure to prevent overwriting of files.
If something goes wrong and Deluge tries to overwrite your files, the file system will put a stop to it.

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

| Configuration file | Modification required | Comment                 |
|--------------------|-----------------------|-------------------------|
| auth               | To Test               | Contains passwords for remote clients to connect to daemon |
| core.conf          | Yes                   | Download directories, torrent file copy directories, plugin directories, etc. |
| labels.conf        | No                    | |
| web.conf           | No                    | |
| autoadd.conf | Yes ||

#### core.conf

If you performed a directory restructuring - e.g. you renamed some directories, categorized the files in your behemoth Downloads folder into directories like 'TV', 'Music', 'Movies', etc. - then you'll need to modify the following parameters in your core.conf file:

* download_location
* move_completed_path
* torrentfiles_location
* autoadd_location
* plugin_location

On your old server, let's assume that you were running Deluge under the user 'bob'. Further, let's also assume that you configured Deluge to do the following:

* Files to be downloaded from an added torrent were initially stored in '/home/bob/Downloads/in_progress'.
* When a torrent was complete, its corresponding files were moved to '/home/bob/Downloads/complete'.
* If you downloaded or moved a .torrent file to '/home/bob/Downloads', then Deluge would automatically add that .torrent file to its download queue.
* Once added, .torrent files were archived in '/home/bob/Downloads/torrent_files'.

In this case, your core.conf file should look something like this: **NOTE**: verify below.

    # .config/deluge/core.conf file
    {
      "file": 1,
      "format": 1
    }{
      ...
      "download_location": "/home/bob/Downloads/in_progress",
      ...
      "copy_torrent_file": true,
      "del_copy_torrent_file": false,
      "torrentfiles_location": "/home/bob/Downloads/torrent_files",
      ...
      "move_completed": true,
      "move_completed_path": "/home/bob/Downloads/complete",
      ...
      "add_paused": true,
      "autoadd_location": "/home/bob/Downloads",
      ...
      "plugins_location": "/home/bob/.config/deluge/plugins",
      ...
    }
      

## Directory Restructuring

Work in progress.