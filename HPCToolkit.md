Monster

```
../configure --prefix=/opt/hpctoolkit/ \
CC=gcc CXX=g++ \
MPICXX=/opt/mpich/dev/gcc/default/bin/mpicxx \
MPICC=/opt/mpich/dev/gcc/default/bin/mpicc \
MPIF77=/opt/mpich/dev/gcc/default/bin/mpifort \
--with-externals=/home/jrhammon/Work/HPCToolkit/hpctoolkit-externals-install  \
--enable-mpi-wrapper --with-papi=/usr
```