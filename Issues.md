
# Current Issues:
## Under a i686-mlfs-linux-musl host, file-5.34 builds with an error:
      CCLD     file
    make[3]: Leaving directory '/home/builder/sources/file-5.34/src'
    make[2]: Leaving directory '/home/builder/sources/file-5.34/src'
    Making all in magic
    make[2]: Entering directory '/home/builder/sources/file-5.34/magic'
    ../src/file -C -m magic
    make[2]: *** [Makefile:807: magic.mgc] Bad system call
    make[2]: Leaving directory '/home/builder/sources/file-5.34/magic'
    make[1]: *** [Makefile:399: all-recursive] Error 1
    make[1]: Leaving directory '/home/builder/sources/file-5.34' 
    make: *** [Makefile:331: all] Error 2
_So far_, I can finish the build with `make -k` and install with `make -k install`. So far no issues yet with `file` not working.

## Porg suddenly will not log the installation of some packages under chroot environment
Strangely with some past builds, porg would fail to log installation of GTK+ and Cmake. But my recent build now logs both. With the current build in progress, porg fails to log the installation of Musl libc.