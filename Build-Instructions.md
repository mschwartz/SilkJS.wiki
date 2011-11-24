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
8. make x64.release  (can do make ia32.release for 32-bit version)
9. cd ~/src
10. sudo apt-get install git
11. git clone git@github.com:mschwartz/SilkJS.git SilkJS

The following prerequisites must be installed before building SilkJS:

1. sudo apt-get install libmm-dev
2. sudo apt-get install libmysqlclient-dev
3. sudo apt-get install libgd2-xpm-dev
4. sudo apt-get install libncurses5-dev
5. sudo apt-get install libssl-dev

## Building for OSX
