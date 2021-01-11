# Generic AMD64/x86_64
Truple: `x86_64-linux-musl`

GCC configure flags:
* `--with-arch=x86-64`

# Generic i686/x86 (32bit)
Truple: `i686-linux-musl`

GCC configure flags:
* `--with-arch=pentium3`
* `--with-tune=pentium-m`

# ODROID-XU4
Truple: `armv7l-linux-musleabihf`

GCC configure flags:
* `--with-arch=armv7-a+neon-vfpv4`
* `--with-tune=cortex-a15.cortex-a7`
* `--with-float=hard`
* `--with-abi=aapcs-linux`
* `--with-mode=thumb`

GCC configure reference: https://gcc.gnu.org/install/configure.html

GCC Architecture+CPU Reference" https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html