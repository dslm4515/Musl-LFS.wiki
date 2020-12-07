# Test Results for GCC

## x86_64 / AMD64
Machine specs:
<ul>
<li>CPU: AMD Athlon(tm) 7750 Dual-Core @ 2.7GHz</li>
<li>RAM: 6 GB DDR2-800 (5.57GB usable)</li>
<li>Swap: 8 GB partition</l>
<li>Storage: SATA3 HDD</li>
<li>GCC: 10.2.0</li>
<li>Binutils: 2.35.1</li>
</ul>

### Results:
|     | Expected Passes | Unexpected Failures | Expected Failures | Unsupported Tests | 
|-----|-----------------|---------------------|-------------------|-------------------|
| g++ |183668           | 200                 | 709               | 7907              | 
| gcc |142767 | 294 | 703 | 3 | 1973 |
| libatomic | 54 | _n/a_ | _n/a_ | _n/a_ | _n/a_ | 
| libgomp* | 2698 | 1 | 4 | 304 | 
| libitm | 42 | _n/a_ | 3 | 1|
| libstdc++ | 13531 | 11 | 93 | 2 | 687 |
| libvtv | 149 | 27 | _n\a_ | _n\a_ |

\* `FAIL: libgomp.c/pr52547.c (test for excess errors)` 

Configure flags:
```
--prefix=/usr --build=x86_64-linux-musl --with-system-zlib --with-isl 
--with-linker-hash-style=gnu --enable-languages=c,c++ --enable-threads=posix 
--enable-clocale=generic --enable-languages=c,c++ --enable-tls 
--enable-libstdcxx-time --enable-fully-dynamic-string --enable-default-pie 
--enable-default-ssp --enable-vtable-verify --enable-linker-build-id 
--enable-fast-character --disable-libstdcxx-pch --disable-nls --disable-multilib 
--disable-bootstrap --disable-symvers --disable-libsanitizer 
--disable-target-libiberty --disable-libunwind-exceptions --disable-libssp 
--disable-libmpx --disable-libmudflap --with-arch=x86-64 --with-pkgversion='Musl-LFS 8.00'
```