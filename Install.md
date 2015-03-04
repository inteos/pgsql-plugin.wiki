For successful build you should choose a proper Makefile based on your Operating System. You can choose from: Linux, OSX and Solaris. Next you need to setup a Makefile variables inside selected makefile:

    BAREOSSRC = bareos.enterprise.git

is where your Bareos source code is available relative to '..' directory.

    plugindir = /opt/bareos/plugins
    sbindir = /opt/bareos/bin
    libdir = /opt/bareos/lib64
    confdir = /opt/bareos/etc

are where you want to install pgsql plugin and utilities.

Next you need to configure and compile Bareos, because plugin compilation require this.
Then finally standard:

    $ make clean
    $ make all
    $ sudo make install 

After make install you should have a plugin (pgsql-fd.so) and related utilities (pgsql-archlog, pgsql-restore) installed on $plugindir and $sbindir. At $confdir you should get an example config file - pgsql.conf. Before usage you should edit this file for your requirements.