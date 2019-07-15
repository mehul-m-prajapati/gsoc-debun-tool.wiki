### Compile and install
```
$ mkdir build
$ cd build
$ ../autogen.sh

$ ../configure --enable-extra-warnings --prefix=/opt/syslog-ng --with-ivykis=internal  --disable-kafka
--with-jsonc=system --disable-env-wrapper --disable-memtrace --enable-tcp-wrapper --enable-linux-caps 
--disable-sun-streams --enable-all-modules --disable-sql --enable-pacct --enable-manpages --with-python=3 --disable-mongodb

$ make all
$ make check
$ make install
```
### Style format
```$ make style-format```
