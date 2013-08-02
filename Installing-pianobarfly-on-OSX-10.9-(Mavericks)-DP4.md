Install [Homebrew](http://brew.sh)

* brew edit gmp

    Add the following under "def install"
    ENV['CC'] = '/usr/bin/gcc'
    ENV['LD'] = '/usr/bin/gcc'
    ENV['CXX'] = '/usr/bin/g++'

* brew install faad
* brew install libmad
* brew install libid3tag
* brew install ffmpeg
* brew install faad2
* brew install json-c
* brew install libgcrypt
* brew install gnutls 
* brew install libao
* CC=clang CFLAGS="-O2 -DNDEBUG -I/usr/local/include" LDFLAGS='-L/usr/local/lib' make