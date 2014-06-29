TODO: Convert from MW to MD.

TODO: Split of all code and put it into the Git repo itself.

= External Resources =

== The MPI Standard ==

The MPI standard is a formal specification document that is backed by the [http://mpi-forum.org/ MPI Forum], but no official standardization body (e.g. [http://www.iso.org/ISO] or [http://www.ansi.org/ ANSI].

Please see [http://mpi-forum.org/docs/docs.html this page] for all of the MPI standardization documents, including the latest version of the standard, [http://mpi-forum.org/docs/mpi-3.0/mpi30-report.pdf MPI 3.0].

== Tutorials ==

The [https://computing.llnl.gov/tutorials/mpi/ LLNL tutorial] is excellent.  The Internet has too many MPI-related tutorials to list them all here.  Search engines can help you find some of them.

== Books ==

I personally recommend [http://www.mcs.anl.gov/research/projects/mpi/usingmpi/ Using MPI] and [http://www.mcs.anl.gov/research/projects/mpi/usingmpi2/index.html Using MPI-2] as a means for learning both the basic and advanced features of MPI.

I recall that [http://www.cs.usfca.edu/~peter/ppmpi/ Peter Pacheco's book] was good, but I lost my copy many years ago and can't certify that my recollection is accurate.

== Profiling ==

External:
* http://mpip.sourceforge.net/

Internal:
* https://svn.mcs.anl.gov/repos/mpi/mpich2/trunk/src/util/mem/trmem.c

= Basic MPI =

These are some very simple programs that start with a basic "Hello, world!" program, demonstrate broadcast and reduce, then bring these together to do the (in)famous Monte Carlo computation of Pi.

See ```mpi/basic``` in the repo.

= Neighbor exchange =

See ```mpi/intermediate``` in the repo.

= Hybrid MPI =

See [https://www.ieeetcsc.org/activities/blog/challenges_for_interoperability_of_runtime_systems_in_scientific_applications Challenges for Interoperability of Runtime Systems in Scientific Applications] for some commentary on using MPI and threads, among other things.

== MPI and threads ==

=== MPI and OpenMP ===

The most common usage of OpenMP is fork-join, in which case <tt>MPI_THREAD_FUNNELED</tt> is sufficient.

==== Example Code ====

Use the makefile provided above if necessary.

<pre>
#include <stdio.h>
#include <stdlib.h>

#ifdef _OPENMP
#include <omp.h>
#else
#warning Your compiler does not support OpenMP, at least with the flags you're using.
#endif

#include <mpi.h>

#define MPI_THREAD_STRING(level)  \
        ( level==MPI_THREAD_SERIALIZED ? "THREAD_SERIALIZED" : \
                ( level==MPI_THREAD_MULTIPLE ? "THREAD_MULTIPLE" : \
                        ( level==MPI_THREAD_FUNNELED ? "THREAD_FUNNELED" : \
                                ( level==MPI_THREAD_SINGLE ? "THREAD_SINGLE" : "THIS_IS_IMPOSSIBLE" ) ) ) )

int main(int argc, char ** argv)
{
    /* These are the desired and available thread support.
       A hybrid code where all MPI calls are made from the main thread can used FUNNELED.
       If threads are making MPI calls, MULTIPLE is appropriate. */
    int requested = MPI_THREAD_FUNNELED, provided;

    /* MPICH2 will be substantially more efficient than OpenMPI 
       for MPI_THREAD_{FUNNELED,SERIALIZED} but this is unlikely
       to be a serious bottleneck. */
    MPI_Init_thread(&argc, &argv, requested, &provided);
    if (provided<requested)
    {
        printf("MPI_Init_thread provided %s when %s was requested.  Exiting. \n",
               MPI_THREAD_STRING(provided), MPI_THREAD_STRING(requested) );
        exit(1);
    }

    int world_size, world_rank;

    MPI_Comm_size(MPI_COMM_WORLD,&world_size);
    MPI_Comm_rank(MPI_COMM_WORLD,&world_rank);

    printf("Hello from %d of %d processors\n", world_rank, world_size);

#ifdef _OPENMP
    #pragma omp parallel
    {
        int omp_id  = omp_get_thread_num();
        int omp_num = omp_get_num_threads();
        printf("MPI rank = %2d OpenMP thread = %2d of %2d \n", world_rank, omp_id, omp_num);
        fflush(stdout);
    }
#else
    printf("MPI rank = %2d \n", world_rank);
    fflush(stdout);
#endif

    MPI_Finalize();
    return 0;
}
</pre>

=== MPI and Pthreads ===

If multiple threads make MPI calls, <tt>MPI_THREAD_SERIALIZED</tt> or  <tt>MPI_THREAD_MULTIPLE</tt> is required, the former if the user code implements mutual exclusion between different thread's access to MPI and the latter if the MPI implementation is expected to do this.

=== Example code ===

This is a simple example that prints out information about MPI, Pthreads and OpenMP used together.

You should submit this job with different values of the environment variables <tt>POSIX_NUM_THREADS</tt> and <tt>OMP_NUM_THREADS</tt>.  On Blue Gene/Q, this test will output where the threads are executing.  On other systems, the hardware affinity information is null.

==== Makefile ====
<pre>
CC      = mpicc
COPT    = -g -O2 -std=gnu99 -fopenmp
LABEL   = gnu

LD      = $(CC)
CFLAGS  = $(COPT)
LDFLAGS = $(COPT) bgq_threadid.o -lm -lpthread

all: mpi_omp_pthreads.x

%.$(LABEL).x: %.o bgq_threadid.o
	$(LD) $(LDFLAGS) $< -o $@

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	$(RM) $(RMFLAGS) *.o *.lst 

realclean: clean
	$(RM) $(RMFLAGS) *.x

</pre>

==== bgq_threadid.c ====
<pre>
#ifdef __bgq__
#include </bgsys/drivers/ppcfloor/spi/include/kernel/location.h>
#endif

/*=======================================*/
/* routine to return the BGQ core number */
/*=======================================*/
int get_bgq_core(void)
{
#ifdef __bgq__
    //int core = Kernel_PhysicalProcessorID();
    int core = Kernel_ProcessorCoreID();
    return core;
#else
    return -1;
#endif
}

/*==========================================*/
/* routine to return the BGQ hwthread (0-3) */
/*==========================================*/
int get_bgq_hwthread(void)
{
#ifdef __bgq__
    //int hwthread = Kernel_PhysicalHWThreadID();
    int hwthread = Kernel_ProcessorThreadID();
    return hwthread;
#else
    return -1;
#endif
}

/*======================================================*/
/* routine to return the BGQ virtual core number (0-67) */
/*======================================================*/
int get_bgq_vcore(void)
{
#ifdef __bgq__
    int hwthread = Kernel_ProcessorID();
    return hwthread;
#else
    return -1;
#endif
}
</pre>

==== mpi_omp_pthreads.c ====
<pre>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <assert.h>
#include <unistd.h>
#include <pthread.h>
#include <omp.h>
#include <mpi.h>

/* this is to ensure that the threads overlap in time */
#define NAPTIME 3

#define MAX_POSIX_THREADS 64

static pthread_t thread_pool[MAX_POSIX_THREADS];

static int mpi_size, mpi_rank;
static int num_posix_threads;

void* foo(void* dummy)
{
    int i, my_pth = -1;
    pthread_t my_pthread = pthread_self();

    for (i=0 ; i<num_posix_threads ; i++)
        if (my_pthread==thread_pool[i]) my_pth = i;
    
    sleep(NAPTIME);

    int my_core = -1, my_hwth = -1;
    int my_omp, num_omp;
    #pragma omp parallel private(my_core,my_hwth,my_omp,num_omp) shared(my_pth)
    {
        sleep(NAPTIME);

        my_core = get_bgq_core();
        my_hwth = get_bgq_hwthread();

        my_omp  = omp_get_thread_num();
        num_omp = omp_get_num_threads();
        fprintf(stdout,"MPI rank = %2d Pthread = %2d OpenMP thread = %2d of %2d core = %2d:%1d \n",
                       mpi_rank, my_pth, my_omp, num_omp, my_core, my_hwth);
        fflush(stdout);

        sleep(NAPTIME);
    }

    sleep(NAPTIME);

    pthread_exit(0);
}

void bar()
{
    sleep(NAPTIME);

    int my_core = -1, my_hwth = -1;
    int my_omp, num_omp;
    #pragma omp parallel private(my_core,my_hwth,my_omp,num_omp)
    {
        sleep(NAPTIME);

        my_core = get_bgq_core();
        my_hwth = get_bgq_hwthread();

        my_omp  = omp_get_thread_num();
        num_omp = omp_get_num_threads();
        fprintf(stdout,"MPI rank = %2d OpenMP thread = %2d of %2d core = %2d:%1d \n",
                       mpi_rank, my_omp, num_omp, my_core, my_hwth);
        fflush(stdout);

        sleep(NAPTIME);
    }
    sleep(NAPTIME);
}

int main(int argc, char *argv[])
{
    int i, rc;
    int provided;
 
    MPI_Init_thread(&argc,&argv,MPI_THREAD_MULTIPLE,&provided);
    if ( provided != MPI_THREAD_MULTIPLE ) exit(1);
 
    MPI_Comm_size(MPI_COMM_WORLD,&mpi_size);
    MPI_Comm_rank(MPI_COMM_WORLD,&mpi_rank);
 
    MPI_Barrier(MPI_COMM_WORLD);
 
    sleep(NAPTIME);

#ifdef __bgq__
    int bg_threadlayout = atoi(getenv("BG_THREADLAYOUT"));
    if (mpi_rank==0) fprintf(stdout,"BG_THREADLAYOUT = %2d\n", bg_threadlayout);
#endif

    num_posix_threads = atoi(getenv("POSIX_NUM_THREADS"));
    if (num_posix_threads<0)                 num_posix_threads = 0;
    if (num_posix_threads>MAX_POSIX_THREADS) num_posix_threads = MAX_POSIX_THREADS;

    if (mpi_rank==0) fprintf(stdout,"POSIX_NUM_THREADS = %2d\n", num_posix_threads);
    if (mpi_rank==0) fprintf(stdout,"OMP_MAX_NUM_THREADS = %2d\n", omp_get_max_threads());
    fflush(stdout);

    if ( num_posix_threads > 0 ) {
        //fprintf(stdout,"MPI rank %2d creating %2d POSIX threads\n", mpi_rank, num_posix_threads); fflush(stdout);
        for (i=0 ; i<num_posix_threads ; i++){
            rc = pthread_create(&thread_pool[i], NULL, foo, NULL);
            assert(rc==0);
        }

        MPI_Barrier(MPI_COMM_WORLD);

        sleep(NAPTIME);

        for (i=0 ; i<num_posix_threads ; i++){
            rc = pthread_join(thread_pool[i],NULL);
            assert(rc==0);
        }
        //fprintf(stdout,"MPI rank %2d joined %2d POSIX threads\n", mpi_rank, num_posix_threads); fflush(stdout);
    } else {
        bar();
    }

    MPI_Barrier(MPI_COMM_WORLD);

    sleep(NAPTIME);

    MPI_Finalize();

    return 0;
}
</pre>

== MPI and PGAS languages ==

The challenge of interoperability between MPI and [[Main_Page#PGAS_models|PGAS languages]] such as [[CAF]] and [[UPC]] is the subject of ongoing research.

One challenge is the mapping between MPI processes, which are not required to be OS processes but are in most implementations, and CAF images, UPC threads or SHMEM processing elements, respectively.  The canonical usage is for a 1-to-1 mapping, although Dinan and coworkers have discussed alternative models for MPI-UPC interoperability in their recent paper (need citation).

= Intermediate MPI =

TODO: Subcommunicators...

TODO: Datatypes...

= One-sided MPI =

See ```mpi/one-sided``` in the repo.

= Active Messages =

See ```mpi/active-messages``` in the repo.

= Advanced MPI =

TODO: Generalized requests...

= MPI and C++ =

https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/340 fixes important issues with the use of C++ datatypes in MPI.

See http://blogs.cisco.com/performance/the-mpi-c-bindings-what-happened-and-why/ and the follow-up for details on what has changed in MPI-3 with respect to C++ support in MPI.

= Performance Considerations =

== Asynchronous Progress ==

Asynchronous progress is essential for performance when using one-sided communication.  Get and Accumulate operations may wait for the target process to make an MPI call before communication can begin.  Additionally, nonblocking send and receive may not match until this happens, thus delaying communication when using the rendezvous protocol (for larger messages).

=== MPICH ===

* Set <tt>MPICH_ASYNC_PROGRESS=1</tt> in your execution environment.

This will spawn a thread for every process and thus you should have one or more spare cores to use this option effectively.

=== Blue Gene/P ===

* Set <tt>DCMF_INTERRUPTS=1</tt> in your execution environment.

This will increase the latency of MPI-1 operations by a noticeable amount but it is essential for asynchronous progress in nonblocking send and receive and especially one-sided communication.

=== Blue Gene/Q ===

* Use the non-legacy variant of MPI.
* Set <tt>PAMID_THREAD_MULTIPLE=1</tt> in your execution environment.

See [[Mira MPI Documentation#Official MPI variants|Blue Gene/Q MPI variants]] for more information.

Unlike most other platforms, asynchronous progress is not going to reduce performance of synchronous communication significantly and may increase the overall performance of MPI by a significant amount.

=== MVAPICH2 ===

I cannot find any mention of these options in the latest documentation so I don't know if they are still accurate.

* Recompile with <tt>--enable-async-progress</tt>.
* Set <tt>MPICH_ASYNC_PROGRESS=1</tt> in your execution environment.

=== Cray ===

This should apply to XE, XK and XC systems, but please verify with the Cray documentation for your system.

* Set <tt>MPICH_NEMESIS_ASYNC_PROGRESS=1</tt>. 
* Set <tt>MPICH_MAX_THREAD_SAFETY=multiple</tt>.
* Launch your job with <tt>aprun -n nproc -r 1 ./a.out</tt> to reserve a hardware thread for the communication thread.

See e.g. [https://cug.org/proceedings/attendee_program_cug2012/includes/files/pap115-file2.pdf Toward MPI Asynchronous Progress on Cray XE Systems] for more information.

=== OpenMPI ===

* Use <tt>MPI_THREAD_MULTIPLE</tt> (this may not work reliably on every platform).
* See documentation for details.  I know far less about OpenMPI as I do about MPICH and its derivatives.

== Blue Gene/P ==

See http://www.alcf.anl.gov/user-guides/bgp-tuning-mpi-bgp.

== Blue Gene/Q ==

See https://www.alcf.anl.gov/user-guides/tuning-mpi-bgq.

= Implementation Details =

TODO: Describe eager versus rendezvous protocols...

== MPICH2 ==

=== Building from Source ===

See http://wiki.mpich.org/mpich/index.php/Git.

=== Implementation Details ===

See [http://wiki.mcs.anl.gov/mpich2/index.php/Category:Design_Documents MPICH2 Design Documents].

== MVAPICH2 ==

=== Important Usage Information ===

See [[MVAPICH2 and processor affinity]] for important information about using hybrid (i.e. MPI+Threads) programming models with MVAPICH.