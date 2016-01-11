The pycloud project can make use of the Stanford Identity-Based Encryption (IBE) library.  The code is provided at [https://github.com/SEI-AMS/id-based-encryption](https://github.com/SEI-AMS/id-based-encryption).  Please note that this code is provided under a different license than pycloud itself.  You must use this version of the IBE library, rather than the original version available from Stanford.  The version provided here has been patched to compile with modern versions of gcc.

**Dependencies**

The IBE Library requires two dependencies on Linux.  The first is libssl shared libraries and header files (www.openssl.org).  The second is the GMP libraries and header files (www.gmplib.org).  You can compile against the 64-bit version of these libraries.  Current versions of these libraries work as of 2015.  Future upgrades may break the IBE library, which is no longer maintained.

**Compile**

After the dependencies are installed, simply cd to the IBE directory and type "make".  You may need to update paths in the Makefile or your LD_LIBRARY_PATH, depending on your Linux version and distribution.  There will be warnings from gcc, which can be ignored.

After the binaries have been compiled, please follow the instructions at [https://github.com/SEI-AMS/pycloud/wiki/IBE-Library-Setup](https://github.com/SEI-AMS/pycloud/wiki/IBE-Library-Setup) to finish IBE setup.