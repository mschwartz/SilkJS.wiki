# Building SilkJS

Currently SilkJS builds on Ubuntu/Linux and Mac OSX.  Building for Ubuntu is rather straightforward, thanks to the apt package management system.  Building for OSX is a bit more complicated as MacPorts is required as well as downloading and manually compiling libraries that SilkJS links with.

## Building for Ubuntu

These instructions are for Ubuntu Oneiric, though they will work for other versions of Ubuntu as well.  I like to build my C/C++ projects in my ~mschwartz/src directory.  Feel free to adapt these instructions to suit your preferences.

See these instructions for how to build v8 with gyp:
http://code.google.com/p/v8/wiki/BuildingWithGYP

1. sudo apt-get install build-essential
2. sudo apt-get install subversion
3. mkdir src
4. cd src
5. svn checkout http://v8.googlecode.com/svn/trunk/ v8-read-only
6. cd v8-read-only
7. make dependencies
8. GYP_GENERATORS=make make x64.release  (can do make ia32.release for 32-bit version)
9. cd ~/src
10. sudo apt-get install git
11. git clone git@github.com:mschwartz/SilkJS.git SilkJS

The following prerequisites must be installed before building SilkJS:

1. sudo apt-get install libmm-dev
2. sudo apt-get install libmysqlclient-dev
3. sudo apt-get install libgd2-xpm-dev
4. sudo apt-get install libncurses5-dev
5. sudo apt-get install libssl-dev
6. sudo apt-get install apache2-util

The apache2-util package installs the ab program, which can be used to benchmark SilkJS and other HTTP servers.

SilkJS should now build:

1. cd ~/src/SilkJS
2. make

To see it works:
1. ./SilkJS httpd/main.js
2. ab -t 30 -c 50 -k http://localhost:9090/anchor.png

## Building for OSX

Building for OSX is much more complicated, and there may be some issues with the new gyp build system that prevent SilkJS from being built for OSX using gyp.

According to the gyp build instructions page (for v8):
    "trying to build x64 targets on Mac currently fails."

That said...

First install Xcode from the App Store.  It's free.

Next, install the command line binary version of SubVersion from this page:
http://www.wandisco.com/subversion/download#osx

Make sure to edit your ~/.profile to include this line at the end:
    export PATH=/opt/subversion/bin:$PATH

Then close and open your shell window again.

1. cd ~
2. mkdir src
3. cd src
4. svn checkout http://v8.googlecode.com/svn/trunk/ v8-read-only
5. cd v8-read-only
6. make dependencies
7. GYP_GENERATORS=make make x64.release  (can do make ia32.release for 32-bit version)

The build fails after step 7, but the libraries are built.  Continue:

8. cd ~/src
9. git clone git@github.com:mschwartz/SilkJS.git SilkJS

Building the dependent libraries:

10. download mm_1.4.2.orig.tar.gz to your ~/src directory
11. cd ~/src && tar xzvfp mm_1.4.2.orig.tar.gz
12. cd mm-1.4.2
13. ./configure
14. make
15. sudo make install

16. download mysql-5.1.58.tar.gz to your ~/src directory
17. cd ~/src && tar xzvfp mysql-5.1.58.tar.gz
18. cd mysql-5.1.58
19. ./configure
20. make
21. sudo make install

22. download libjpeg8_8b.orig.tar.gz to your ~/src directory
23. cd ~/src && tar xzvfp libjpeg8_8b.orig.tar.gz
24. cd jpeg-8b
25. ./configure
26. make
27. sudo make install

28. download libgd2_2.0.36~rc1~dfsg.orig.tar.gz to your ~/src directory
29. cd ~/src && tar xzvfp libgd2_2.0.36~rc1~dfsg.orig.tar.gz
30. cd libgd2_2.0.36~rc1~dfsg.orig.tar.gz
31. ./configure
32. make
33. sudo make install
