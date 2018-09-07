I installed CASA release 5.3 in Ubuntu-server 16.04 following the two methods in CASAdocs and https://casaguides.nrao.edu/index.php/Installing_CASA, but there have always been problems.

The binaries are precompiled, so you just need to unpack the tarball and you can then run casa directly in the terminal.
cd Downloads
tar xfzv casa*

However, although the environmental variable is seted, casa can not be run in other paths, except the following way
cd casa-*el7/bin
./casa
It will create a directory ~/.casa and update with its config, then start the program.

This problem is solved by making a symlink to it in a path location. For example, if you left it in /softwares (you might prefer to move it somewhere else), you could do something like:

sudo ln -s /home/xxx/softwares/casa-release-5.3.0-el6/bin/casa /usr/local/bin/casa

Then you could run it from anywhere just by typing casa.