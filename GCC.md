= Overview =

See http://gcc.gnu.org/

= Compiling from Source =

== Documentation ==

* http://gcc.gnu.org/wiki/InstallingGCC
* http://gcc.gnu.org/install/configure.html
* http://gcc.gnu.org/onlinedocs/gcc/i386-and-x86-64-Options.html

== Settings ==

* Tukey (new ALCF visualization cluster)
<pre>
export GCC_BUILD=$HOME/TUKEY/GCC
export GCC_DIR=/soft/compilers/gcc/4.8.1 
export CPU=barcelona
</pre>

* Eureka (old ALCF visualization cluster)
<pre>
export GCC_BUILD=/scratch
export GCC_DIR=/soft/apps/gcc-4.8.1
export CPU=native
</pre>

* Hokiespeed
<pre>
export GCC_BUILD=/tmp
export GCC_DIR=$HOME/GCC/gcc-4.8.1
export CPU=corei7
</pre>

* Odyssey
<pre>
export GCC_BUILD=/scratch/$USER
export GCC_DIR=$HOME/GCC/gcc-4.8.1
#export CPU=bdver2
export CPU=native
</pre>

* Kayla (see http://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html and http://gcc.gnu.org/wiki/ARMv7)
<pre>
export GCC_BUILD=/tmp/$USER
export GCC_DIR=$HOME/GCC/gcc-4.8.1
export CPU=armv7-a
</pre>

* Other
** If you want to use these instructions to build on another system, your best bet is to set <tt>CPU=generic</tt> or <tt>CPU=native</tt> unless you are sure you know what your CPU architecture is.
** Building in <tt>/tmp</tt> will be very fast because Linux implements this as a ramdisk but you will need a lot of space.  I found that 4 GB was not enough to build GCC on Eureka.

== Dependencies ==

http://gcc.gnu.org/wiki/InstallingGCC will tell you to just run <tt>./contrib/download_prerequisites</tt> instead of installing GMP, MPFR and MPC yourself.  I choose to do it the hard way in part because I can run these builds in parallel with the Cloog and ISL ones, thereby reducing the overall build time.

You can build GMP then MPFR then MPC at the same time you are building Cloog then ISL, i.e. the dependency graph looks like this:
<pre>
GMP ---- MPFR ---- MPC ----|
  \                        |-----GCC
   \----ISL ---- Cloog ----|
</pre>

=== GMP 4.3.2 ===
<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/gmp-4.3.2.tar.bz2 && \
tar -xjf gmp-4.3.2.tar.bz2 && \
cd gmp-4.3.2 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR && \
make -j10 && \
make check && \
make install ; \
cd $GCC_BUILD ; \
</pre>

=== MPFR 2.4.2 ===
<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/mpfr-2.4.2.tar.bz2 && \
tar -xjf mpfr-2.4.2.tar.bz2 && \
cd mpfr-2.4.2 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp=$GCC_DIR && \
make -j10 && \
make check && \
make install ; \
cd $GCC_BUILD ; \
</pre>

=== MPC 0.8.1 ===
<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/mpc-0.8.1.tar.gz && \
tar -xzf mpc-0.8.1.tar.gz && \
cd mpc-0.8.1 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp=$GCC_DIR --with-mpfr=$GCC_DIR && \
make -j10 && \
make check && \
make install ; \
cd $GCC_BUILD ; \
</pre>

=== ISL 0.11.1 ===
<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/isl-0.11.1.tar.bz2 && \
tar -xjf isl-0.11.1.tar.bz2 && \
cd isl-0.11.1 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp-prefix=$GCC_DIR --with-gcc-arch=$CPU && \
make -j10 && \
make check && \
make install ; \
cd $GCC_BUILD ; \
</pre>

=== Cloog 0.18.0 ===
<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/cloog-0.18.0.tar.gz && \
tar -xzf cloog-0.18.0.tar.gz && \
cd cloog-0.18.0 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp-prefix=$GCC_DIR --with-isl-prefix=$GCC_DIR --with-gcc-arch=$CPU && \
make -j10 && \
make check && \
make install ; \
cd $GCC_BUILD ; \
</pre>

== GCC 4.8.1 ==

Before this step, you need to set the following (e.g. in <tt>~/.bashrc</tt>):
<pre>
export LD_LIBRARY_PATH=$GCC_DIR/lib:$LD_LIBRARY_PATH
</pre>
Without this, you cannot configure GCC because the shared libraries for the dependencies will not be found.

<pre>
cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-4.8.1/gcc-4.8.1.tar.bz2 && \
tar -xjf gcc-4.8.1.tar.bz2 && \
cd gcc-4.8.1 && \
mkdir build && \
cd build  && \
../configure \
--enable-threads=posix \
--enable-checking=release \
--with-system-zlib \
--enable-__cxa_atexit \
--enable-languages=c,c++,fortran \
--with-tune=$CPU \
--enable-bootstrap \
--enable-lto \
--with-gmp=$GCC_DIR \
--with-mpfr=$GCC_DIR \
--with-mpc=$GCC_DIR \
--with-cloog=$GCC_DIR \
--with-isl=$GCC_DIR --disable-isl-version-check \
--prefix=$GCC_DIR && \
make -j10 && \
make install ; \
cd $GCC_BUILD
</pre>

== Total Automation ==

=== Compact ===

This script was generously provided by Rob Latham, who knows a lot more about Bash than I do.

This is yet to be verified...
<pre>
#!/bin/bash +x

JNUM=4

FTP_HOST=ftp://gcc.gnu.org/pub/gcc

GMP_VERSION=4.3.2
MPFR_VERSION=2.4.2
MPC_VERSION=0.8.1
ISL_VERSION=0.11.1
CLOOG_VERSION=0.18.0
GCC_VERSION=4.8.2

CPU=native

GCC_DIR=$HOME/work/tmp/GCC/gcc-$GCC_VERSION
GCC_BUILD=${GCC_DIR}/tmp

mkdir -p ${GCC_BUILD}


# process_lib: download, configure, build, install one of the gcc prerequisite
# libraries
# usage: process_lib <library> <version> <suffix> <path> <doodad> <configure_args>
#

process_lib() {
    cd ${GCC_BUILD}
    TOOL=$1
    TDIR=${TOOL}-${2}
    FILE=${TDIR}.tar.${3}
    INSTALLED=${GCC_DIR}/$5
    if [ -d ${TDIR} ] ; then
	echo ${TDIR} already exists! Using existing copy.
    else
	if [ -f ${FILE} ] ; then
	    echo ${FILE} already exists! Using existing copy.
	else
	    wget ${FTP_HOST}/$4/${FILE}
	fi
	echo Unpacking ${FILE}
	tar -xaf ${FILE}
    fi
    if [ -f ${INSTALLED} ] ; then
	echo ${INSTALLED} already exists! Skipping build.
    else
	cd ${GCC_BUILD}/${TDIR}
	mkdir build ; cd build

	../configure --prefix=${GCC_DIR} $6 && make -j ${MAKE_JNUM} && make install
	if [ "x$?" != "x0" ] ; then
	    echo FAILURE 1
	    exit
	fi
    fi
}

process_lib gmp $GMP_VERSION bz2 infrastructure include/gmp.h
process_lib mpfr $MPFR_VERSION bz2 infrastructure include/mpfr.h "--with-gmp=$GCC_DIR"
process_lib mpc $MPC_VERSION gz infrastructure include/mpc.h "--with-gmp=$GCC_DIR"
process_lib isl $ISL_VERSION bz2 infrastructure include/isl.h "--with-gmp-prefix=$GCC_DIR \
--with-gcc-arch=$CPU"
process_lib cloog $CLOOG_VERSION gz infrastructure include/cloog.h "--with-gmp-prefix=$GCC_DIR \
--with-isl-prefix=$GCC_DIR --with-gcc-arch=$CPU"


process_lib gcc $GCC_VERSION bz2 releases/gcc-$GCC_VERSION /bin/gcc "
  --enable-threads=posix \
  --enable-checking=release \
  --with-system-zlib \
  --enable-__cxa_atexit \
  --enable-languages=c,c++,fortran \
  --with-tune=$CPU \
  --enable-bootstrap \
  --enable-lto \
  --with-gmp=$GCC_DIR \
  --with-mpfr=$GCC_DIR \
  --with-mpc=$GCC_DIR \
  --with-cloog=$GCC_DIR \
  --with-isl=$GCC_DIR --disable-isl-version-check
</pre>

=== Redundant ===
<pre>#!/bin/bash +x

JNUM=30

FTP_HOST=ftp://gcc.gnu.org/pub/gcc

GMP_VERSION=4.3.2
MPFR_VERSION=2.4.2
MPC_VERSION=0.8.1
ISL_VERSION=0.11.1
CLOOG_VERSION=0.18.0
GCC_VERSION=4.8.2

CPU:=native

GCC_DIR=$HOME/GCC/gcc-$GCC_VERSION
GCC_BUILD=${GCC_DIR}/tmp

mkdir -p ${GCC_BUILD}

cd ${GCC_BUILD}
TOOL=gmp
TDIR=${TOOL}-${GMP_VERSION}
FILE=${TDIR}.tar.bz2
INSTALLED=${GCC_DIR}/include/gmp.h
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/infrastructure/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xjf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  ./configure --prefix=${GCC_DIR} && make -j ${MAKE_JNUM} && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi

cd ${GCC_BUILD}
TOOL=mpfr
TDIR=${TOOL}-${MPFR_VERSION}
FILE=${TDIR}.tar.bz2
INSTALLED=${GCC_DIR}/include/mpfr.h
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/infrastructure/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xjf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  ./configure --prefix=${GCC_DIR} --with-gmp=$GCC_DIR && make -j ${MAKE_JNUM} && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi

cd ${GCC_BUILD}
TOOL=mpc
TDIR=${TOOL}-${MPC_VERSION}
FILE=${TDIR}.tar.gz
INSTALLED=${GCC_DIR}/include/mpc.h
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/infrastructure/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xzf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  ./configure --prefix=${GCC_DIR} --with-gmp=$GCC_DIR && make -j ${MAKE_JNUM} && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi

cd ${GCC_BUILD}
TOOL=isl
TDIR=${TOOL}-${ISL_VERSION}
FILE=${TDIR}.tar.bz2
INSTALLED=${GCC_DIR}/include/isl.h
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/infrastructure/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xjf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  ./configure --prefix=${GCC_DIR} --with-gmp-prefix=$GCC_DIR --with-gcc-arch=$CPU && make -j ${MAKE_JNUM} && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi

cd ${GCC_BUILD}
TOOL=cloog
TDIR=${TOOL}-${CLOOG_VERSION}
FILE=${TDIR}.tar.gz
INSTALLED=${GCC_DIR}/include/cloog.h
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/infrastructure/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xzf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  ./configure --prefix=$GCC_DIR --with-gmp-prefix=$GCC_DIR --with-isl-prefix=$GCC_DIR --with-gcc-arch=$CPU && make -j ${MAKE_JNUM} && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi

cd ${GCC_BUILD}
TOOL=gcc
TDIR=${TOOL}-${GCC_VERSION}
FILE=${TDIR}.tar.bz2
INSTALLED=${GCC_DIR}/bin/gcc
if [ -d ${TDIR} ] ; then
  echo ${TDIR} already exists! Using existing copy.
else
  if [ -f ${FILE} ] ; then
    echo ${FILE} already exists! Using existing copy.
  else
    wget ${FTP_HOST}/releases/gcc-${GCC_VERSION}/${FILE}
  fi
  echo Unpacking ${FILE}                                                                                                                                              
  tar -xjf ${FILE}
fi
if [ -f ${INSTALLED} ] ; then
  echo ${INSTALLED} already exists! Skipping build.
else
  cd ${GCC_BUILD}/${TDIR}
  # see http://gcc.gnu.org/wiki/FAQ#gnu_stubs-32.h
  # for info about --disable-multilib
  mkdir build && cd build  && \
  ../configure \
  --disable-multilib \
  --enable-threads=posix \
  --enable-checking=release \
  --with-system-zlib \
  --enable-__cxa_atexit \
  --enable-languages=c,c++,fortran \
  --with-tune=$CPU \
  --enable-bootstrap \
  --enable-lto \
  --with-gmp=$GCC_DIR \
  --with-mpfr=$GCC_DIR \
  --with-mpc=$GCC_DIR \
  --with-cloog=$GCC_DIR \
  --with-isl=$GCC_DIR --disable-isl-version-check \
  --prefix=$GCC_DIR && \
  make -j$JNUM && make install
  if [ "x$?" != "x0" ] ; then
    echo FAILURE 1
    exit
  fi
fi
</pre>

=== Old ===

<pre>
#!/bin/bash +x

export GCC_VER=4.8.2
export JNUM=8

mkdir $GCC_BUILD

cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/gmp-4.3.2.tar.bz2 && \
tar -xjf gmp-4.3.2.tar.bz2 && \
cd gmp-4.3.2 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR && \
make -j$JNUM && \
make check && \
make install ; \
cd $GCC_BUILD ; \


cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/mpfr-2.4.2.tar.bz2 && \
tar -xjf mpfr-2.4.2.tar.bz2 && \
cd mpfr-2.4.2 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp=$GCC_DIR && \
make -j$JNUM && \
make check && \
make install ; \
cd $GCC_BUILD ; \


cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/mpc-0.8.1.tar.gz && \
tar -xzf mpc-0.8.1.tar.gz && \
cd mpc-0.8.1 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp=$GCC_DIR --with-mpfr=$GCC_DIR && \
make -j$JNUM && \
make check && \
make install ; \
cd $GCC_BUILD ; \


cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/isl-0.11.1.tar.bz2 && \
tar -xjf isl-0.11.1.tar.bz2 && \
cd isl-0.11.1 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp-prefix=$GCC_DIR --with-gcc-arch=$CPU && \
make -j$JNUM && \
make check && \
make install ; \
cd $GCC_BUILD ; \


cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/infrastructure/cloog-0.18.0.tar.gz && \
tar -xzf cloog-0.18.0.tar.gz && \
cd cloog-0.18.0 && \
mkdir build && \
cd build && \
../configure --prefix=$GCC_DIR --with-gmp-prefix=$GCC_DIR --with-isl-prefix=$GCC_DIR --with-gcc-arch=$CPU && \
make -j$JNUM && \
make check && \
make install ; \
cd $GCC_BUILD ; \


cd $GCC_BUILD && \
wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-$GCC_VER/gcc-$GCC_VER.tar.bz2 && \
tar -xjf gcc-$GCC_VER.tar.bz2 && \
cd gcc-$GCC_VER && \
mkdir build && \
cd build  && \
../configure \
--enable-threads=posix \
--enable-checking=release \
--with-system-zlib \
--enable-__cxa_atexit \
--enable-languages=c,c++,fortran \
--with-tune=$CPU \
--enable-bootstrap \
--enable-lto \
--with-gmp=$GCC_DIR \
--with-mpfr=$GCC_DIR \
--with-mpc=$GCC_DIR \
--with-cloog=$GCC_DIR \
--with-isl=$GCC_DIR --disable-isl-version-check \
--prefix=$GCC_DIR && \
make -j$JNUM && \
make install ; \
cd $GCC_BUILD
</pre>

== Blue Gene/Q ==

=== Step 1 - Download patches and build scripts ===
<pre>
wget https://repo.anl-external.org/repos/bgq-driver/V1R2M1/bgq-V1R2M1-toolchain.tar
tar -xf bgq-V1R2M1-toolchain.tar
rpm2cpio bgq-V1R2M1-toolchain-4.7.2-1.2.1-0.ppc64.rpm | cpio -idmv
mv ./bgsys/drivers/V1R2M1/ppc64/toolchain-4.7.2 .
rmdir -p bgsys/drivers/V1R2M1/ppc64/
</pre>

You should now see this:
<pre>
[jhammond@vestalac1 tmp]$ ls -l toolchain-4.7.2
total 584
-rw-r--r-- 1 jhammond catalyst  42405 Jul 17 22:14 binutils-2.23.2.diff
-rwxr-xr-x 1 jhammond catalyst  11964 Jul 17 22:14 buildToolChain.sh
-rw-r--r-- 1 jhammond catalyst  38335 Jul 17 22:14 gcc-4.7.2.diff
-rw-r--r-- 1 jhammond catalyst  88089 Jul 17 22:14 gdb-7.2.diff
-rw-r--r-- 1 jhammond catalyst 202239 Jul 17 22:14 glibc-2.12.2.diff
-rw-r--r-- 1 jhammond catalyst 160845 Jul 17 22:14 glibc-2.17.diff
-rw-r--r-- 1 jhammond catalyst  25689 Jul 17 22:14 gnu.diff
-rw-r--r-- 1 jhammond catalyst    214 Jul 17 22:14 gnu-prepatch.sum
-rw-r--r-- 1 jhammond catalyst   3001 Jul 17 22:14 README.toolchain
-rwxr-xr-x 1 jhammond catalyst   3541 Jul 17 22:14 retrieveToolChains.sh
</pre>

=== Step 2 - Download unmodified toolchain sources ===
<pre>
cd toolchain-4.7.2
export BASE=$PWD
./retrieveToolChains.sh
# ./buildToolChain.sh --gnu . --patches . --numcpus 16 --target $BASE/GCC/4.7.2 --mpclib $BASE/GCC/mpc-0.8.1
mkdir gnu
tar -C gnu -xjf binutils-2.23.2.tar.bz2
tar -C gnu -xjf gcc-4.7.2.tar.bz2
tar -C gnu -xzf gdb-7.2a.tar.gz
tar -C gnu -xzf glibc-2.12.2.tar.gz
tar -C gnu -xzf mpc-0.8.1.tar.gz
</pre>

Now you see this:
<pre>
[jhammond@vestalac1 toolchain-4.7.2]$ ll gnu
total 20K
drwxr-xr-x 17 jhammond catalyst 4.0K Sep 11 22:11 binutils-2.23.2
drwxr-xr-x 30 jhammond catalyst 4.0K Sep 20  2012 gcc-4.7.2
drwxr-xr-x 16 jhammond catalyst 4.0K Aug 18  2011 gdb-7.2
drwxr-xr-x 68 jhammond catalyst 4.0K Dec 13  2010 glibc-2.12.2
drwxr-xr-x  5 jhammond catalyst 4.0K Dec  7  2009 mpc-0.8.1
</pre>

=== Step 3 - Patch toolchain files and prepare to build ===
<pre>
cd $BASE/gnu/binutils-2.23.2 && patch -p0 -E < $BASE/binutils-2.23.2.diff
cd $BASE/gnu/gcc-4.7.2 && patch -p0 -E < $BASE/gcc-4.7.2.diff
cd $BASE/gnu/gdb-7.2 && patch -p0 -E < $BASE/gdb-7.2.diff
cd $BASE/gnu/glibc-2.12.2 && patch -p0 -E < $BASE/glibc-2.12.2.diff
cd $BASE/gnu && patch -p2 -E < $BASE/gnu.diff
rm $BASE/gnu/glibc-2.12.2/sysdeps/powerpc/powerpc64/memset.S
rm $BASE/gnu/glibc-2.12.2/sysdeps/powerpc/powerpc64/memcpy.S
chmod +x $BASE/gnu/mkhost.sh
cd $BASE/gnu/mpc-0.8.1 && ./configure --prefix=$BASE/gnu-linux-4.7.2 && make && make install
</pre>

=== Step 4 - Build toolchain ===

Search and replace <tt>--with-mpc-lib=/usr/local/lib</tt> with <tt>--with-mpc=${BASE}/gnu-linux-4.7.2</tt> (<tt>%s/mpc-lib=\/usr\/local\/lib/mpc=\${BASE}\/gnu-linux-4\.7\.2/g</tt>) in <tt>$BASE/gnu/Makefile.linux.glibc.4.7.2</tt> .

Search and replace <tt>LD_LIBRARY_PATH=/usr/local/lib</tt> with <tt>LD_LIBRARY_PATH=${BASE}/gnu-linux-4.7.2/lib:${BGQ_CROSS_TOOLS_DIR}:/usr/local/lib</tt> (<tt>%s/LD_LIBRARY_PATH=\/usr/LD_LIBRARY_PATH=\${BASE}\/gnu-linux-4.7.2\/lib:\${BGQ_CROSS_TOOLS_DIR}:\/usr/g</tt>) in <tt>$BASE/gnu/Makefile.linux.glibc.4.7.2</tt> .

<pre>
cd $BASE/gnu/gcc-4.7.2
./contrib/download_prerequisites
cd $BASE
make -l16 -f $BASE/gnu/Makefile.linux.glibc.4.7.2 \
BGQ_HOST_OS=ppc64 \
BGQ_LINUX_HEADER=/usr/include \
BGQ_CROSS_TOOLS_DIR=$BASE/gnu-linux-4.7.2 \
BGQ_BUILD_DIR=$BASE \
BGQ_CROSS_TARGET_ARCH='powerpc64-bgq-linux' \
BGQ_MAKEOPT="-l16"
</pre>

=== Alternative Step 4 - Build toolchain ===

The aforementioned Step 4 is not working for me right now, but the following is nowhere near complete yet.
<pre>
mkdir $BASE/gnu/build-binutils ; \
cd $BASE/gnu/build-binutils && \
$BASE/gnu/binutils-2.23.2/configure \
--prefix=$BASE/gnu-linux-4.7.2 \
--disable-nls \
--enable-multilib \
--enable-gold \
--enable-pluggins \
--enable-install-libbfd \
--target=powerpc64-bgq-linux
</pre>
