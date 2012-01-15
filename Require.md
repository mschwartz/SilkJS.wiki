SilkJS supports the CommonJS require 1.1 specification.

To use require(), you need to include('lib/require.js') in your (main) program.

In order to implement require, the Global Object has been reworked (as of Jan 15, 2012).  Instead of polluting the global space with objects like fs, net, process, etc., the native/builtin classes/objects are now in the global.builtin object.  This allows a fs module to access the native builtin fs functions via builtin.fs.whatever.

The require() function takes one argument, a module ID.  If the module ID is builtin/fs, builtin/net, builtin/process, etc., the specified built-in object/class is returned.

Otherwise, require() searches for module ID using require.path array.  Each element of this array is a prioritized search path that is used to attempt to locate the module.  If module ID does not end with .js, and its source file is not found, then .js is appended.  The default search path is 'modules' then '/usr/share/silkjs/modules."  

If the module ID is an absolute path (starts with '/') or relative path (starts with '../' or './'), then only that path is searched.

