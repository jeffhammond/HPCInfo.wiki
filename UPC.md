# Language Standard 

See the [UPC specification repo on Google Code](http://code.google.com/p/upc-specification/).


# Implementations 

* Cray has a high-quality UPC implementation in their compiler toolchain.  Obviously, you need to own a Cray supercomputer to have the Cray UPC compiler.  The Cray UPC compiler targets [[DMAPP]] as the low-level runtime system.

* [http://upc.lbl.gov/](Berkeley UPC) is based upon source-to-source translation of UPC to C with UPCR (UPC Runtime) calls.  Berkeley UPCR uses [http://gasnet.cs.berkeley.edu/](GASNet), which is a high-quality PGAS and active-message runtime library that runs on almost every machine known to me.

* [http://www.gccupc.org/](GCC UPC), or GUPC, is a high-quality UPC compiler that uses the Berkeley UPCR or their own shared-memory runtime.

* Other vendors support UPC, including IBM and HP, but I have no experience with those.

# Documentation

[http://upc.lbl.gov/docs/](Berkeley UPC documentation)

[http://upc.gwu.edu/](GWU UPC page)

# Sample Programs 

See ./upc in this repo.  If you have a [[Cray]] XE6 and do <tt>module swap PrgEnv-pgi PrgEnv-cray</tt>, you can use the Makefile.  

See [http://www.nersc.gov/users/computational-systems/hopper/programming/PGAS/](NERSC's PGAS page) for details about running on Hopper.
