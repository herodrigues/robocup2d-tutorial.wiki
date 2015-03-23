The following steps were tested and executed using Ubuntu Linux.

### Configuring the environment and installing the server and monitor

**ONLY FOR UBUNTU**

Open a terminal and run the following commands:

```bash
$ sudo apt-add-repository ppa:gnurubuntu/rubuntu
```
This will automatically add an entry to  your source list based on your Ubuntu version.

**ANOTHER LINUX VERSION**

If you're using another Linux distribution, it is recommended to add the repository of the last Ubuntu version, which is now saucy:

Create the file:
```bash
sudo gedit /etc/apt/sources.list.d/robocup.list
```

Add the lines:
```bash
deb http://ppa.launchpad.net/gnurubuntu/rubuntu/ubuntu saucy main 
deb-src http://ppa.launchpad.net/gnurubuntu/rubuntu/ubuntu saucy main 
```
Save and close the file.

You can now continue with the following steps:

```bash
$ sudo apt-get update
$ sudo apt-get install g++
$ sudo apt-get install build-essential
$ sudo apt-get install libboost-all-dev
$ sudo apt-get install qt4-dev-tools
$ sudo apt-get install rcssserver
$ sudo apt-get install rcssmonitor
```

Go to the Robocup's official repository on SourgeForge by clicking [here](http://en.sourceforge.jp/projects/rctools/releases/).

Download these files:
- librcsc
- agent2d

Currently, the last versions of agent2d and librcsc are: [agent2d-3.1.1](http://en.sourceforge.jp/projects/rctools/downloads/55186/agent2d-3.1.1.tar.gz/) and [librcsc-4.1.1](http://en.sourceforge.jp/projects/rctools/downloads/51941/librcsc-4.1.0.tar.gz/). Go to the directory where you have saved the downloaded files and follow these steps (do it in this exact order!):  _Note that x.x.x is the downloaded file version._

Open a terminal and extract the files:

```bash
$ tar -zxpf librcsc-x.x.x.tar.gz
$ tar -zxpf agent2d-x.x.x.tar.gz
```

**NOTE**: all the directories names where the librcsc files are saved must not contain spaces.


### Installing librcsc


**IMPORTANT:** _Information about all players are written in a log in which the dot(.) is used as decimal separator. Some languages,  as Portuguese, use comma as decimal separator causing an I/O error. 
Your system language must be English. If it is not, run the command `export LC_NUMERIC="C"` on a terminal to avoid any issues._

```bash 
$ cd librcsc-x.x.x/
```

Run the commands:

**Note:** _If you have permission problems in the first step, instead of_ `./configure` _execute_ `sh ./configure`.

```bash 
$ ./configure
$ make
$ sudo make install
```

### Installing agent2d

```bash 
$ cd agent2d-x.x.x/
```

Run: 

```bash 
$ ./configure
$ make
$ sudo make install
```

### (Optional) Installing the soccerwindow2 monitor

There is another monitor which has more detailed information about matches and players information. This monitor is used in the official Robocup World Cup. If you wish to install it, just run these commands:

In the RoboCup repository cited above in this tutorial, download this [file](http://en.sourceforge.jp/projects/rctools/downloads/51942/soccerwindow2-5.1.0.tar.gz/).

Open a terminal and run:

```bash 
$ tar -zxpf soccerwindow2-x.x.x.tar.gz
```

```bash
$ cd soccerwindow2-x.x.x.tar.gz
```

```bash 
$ ./configure
$ make
$ sudo make install
```

It might be shown the follow errors:

```bash
/usr/bin/ld: cannot find -laudio
/usr/bin/ld: cannot find -lpng
/usr/bin/ld: cannot find -lgobject-2.0
/usr/bin/ld: cannot find -lXi
/usr/bin/ld: cannot find -lXrender
/usr/bin/ld: cannot find -lfreetype
/usr/bin/ld: cannot find -lfontconfig
```
To fix that, run:

```bash
$ sudo apt-get install libaudio-dev
$ sudo apt-get install libgtk-3-dev
```

### Conclusion

With all done, it is time to run a match and test if everything has done with no errrors. 
See the next tutorial [here](https://github.com/herodrigues/robocup2d/wiki/Running-a-match-with-agent2d).