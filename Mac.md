A Mac is not a supercomputer but I had to sell out and get one so I have to tolerate the development environment.  I have a number of Linux virtual machines via VirtualBox but sometimes I am too lazy to boot up Debian.

## BLAS and LAPACK

```LIBS=-framework Accelerate```.  Read <tt>man Accelerate</tt> for more information.

## LLVM

[[LLVM]] is a fantastic compiler toolchain.  That it is the default on Mac is perhaps the only way in which Mac is superior to Linux for development.  Of course, one can use GCC on Mac and LLVM on Linux, so this is not a significant difference.

## Homebrew

- http://brew.sh/
- http://www.commandlinefu.com/commands/view/4831/update-all-packages-installed-via-homebrew (<tt>brew update && brew install `brew outdated`</tt>)

### LLVM

```
brew install --HEAD llvm35 --with-clang --with-libcxx --rtti
```

## Macports =

'''I abandoned Macports completely after it switched my ABI to i386 without asking and broke absolutely everything horribly.  Now I use Homebrew instead.'''

- http://superuser.com/questions/80168/how-to-uninstall-all-unused-versions-of-a-macports-package-at-once
- http://stackoverflow.com/questions/10319314/prevent-macports-from-installing-pre-built-package (in particular <tt>port -s -v install package +options</tt>)

### GCC

- http://stackoverflow.com/questions/8361002/how-to-use-the-gcc-installed-in-macports
- http://superuser.com/questions/423254/macports-gcc-select-error-trying-to-exec-i686-apple-darwin11-llvm-gcc-4-2

### MPICH

I forget stuff like this...

```
sudo port install mpich +gcc47
```

### Octave

Octave requires ARPACK, which defaults to using OpenMPI, but I want to use MPICH for everything.  I also prefer Accelerate to ATLAS, if for no other reason than ATLAS takes forever to build.

```
port install arpack +mpich -openmpi
port install octave +accelerate -atlas
```
