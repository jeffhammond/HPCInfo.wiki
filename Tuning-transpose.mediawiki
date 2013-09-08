== Example ==

=== transpose.c ===
<pre>
#include <stdio.h>
#include <stdlib.h>
#include <assert.h>
#include <string.h>

#ifdef OMP
#    include <omp.h>
#    ifndef _OPENMP
#        error You requested OpenMP but the compiler is not providing it.
#    endif
#    define OMP_MIN_SIZE 100
#endif

#ifdef MPI
#   include <mpi.h>
#   ifdef HPM
#      include "hpm.h"
#   endif
#endif

#include "getticks.c"
#include "safemalloc.h"

#define ALIGNMENT 128
#define REPEAT 16

int main(int argc, char* argv[])
{
    int rank = 0;

#ifdef MPI
    int rc;
    int provided;
    rc = MPI_Init_thread( &argc , &argv , MPI_THREAD_FUNNELED , &provided ); assert( rc == MPI_SUCCESS );
    rc = MPI_Comm_rank( MPI_COMM_WORLD , &rank ); assert( rc == MPI_SUCCESS );
#endif
#ifdef HPM
    HPM_Init();
#endif

    int min = ( argc>1 ? atoi(argv[1]) : 2 );
    int max = ( argc>2 ? atoi(argv[2]) : 400 );
    int inc = ( argc>3 ? atoi(argv[3]) : 1 );

    if ( rank == 0 )
    {
        unsigned long long * d0 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d1 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d2 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d3 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d4 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d5 = safemalloc( max * sizeof(unsigned long long) );
        unsigned long long * d6 = safemalloc( max * sizeof(unsigned long long) );

        /*              12345678901234567890123456789012 */
        char * name0 = "memcpy";
        char * name1 = "loop copy";
        char * name2 = "basic + s1S";
        char * name3 = "basic + s1L";
        char * name4 = "pur 4x4 + s1L";
        char * name5 = "mur 4x4 + s1L";
        char * name6 = "murv 4x4 + s1L";

#ifdef OMP
        printf( "# starting test: OpenMP ON with %d threads... \n", omp_get_max_threads() );
        fprintf( stderr , "starting test: OpenMP ON with %d threads... \n", omp_get_max_threads() );
#else
        printf( "# starting test: OpenMP OFF... \n" );
        fprintf( stderr , "starting test: OpenMP OFF... \n" );
#endif
        printf( "# sN[S/L] = stride-N [store/load] \n" );
        printf( "# pur  = pragma unroll \n" );
        printf( "# mur  = manual unroll \n" );
        printf( "# murv = manual unroll and vectorize \n" );

#ifdef DEBUG
        fprintf( stderr , "sN[S/L] = stride-N [store/load] \n" );
        fprintf( stderr , "pur  = pragma unroll \n" );
        fprintf( stderr , "mur  = manual unroll \n" );
        fprintf( stderr , "murv = manual unroll and vectorize \n" );
        fprintf( stderr , "%4s %8s %16s %16s %16s %16s %16s %16s \n" , "n" , name0 , name1 , name2 , name3 , name4 , name5 , name6);
        fflush( stderr );
#endif

        for ( int n=min ; n<max ; n+=inc )
        {
            int i, j, n4;
            int N = (n*n);

            double * A;
            double * B;
     
            unsigned long long t0, t1;

            A = safemalloc( N * sizeof(double) );
            B = safemalloc( N * sizeof(double) );
     
            int k = 0;
#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
            for ( i=0 ; i<n ; i++ )
                for ( j=0 ; j<n ; j++ )
                    A[i*n+j] = (double)(k++);

#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
            for ( i=0 ; i<n ; i++ )
                for ( j=0 ; j<n ; j++ )
                    B[i*n+j] = 0.0;

            /* reference - memcpy */ 
#ifdef HPM
            HPM_Start(name0);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
                memcpy( B , A , N );

            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name0);
#endif
            d0[n] = (t1-t0)/REPEAT;

            /* reference - direct copy */
#ifdef HPM
            HPM_Start(name1);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
                for ( i=0 ; i<n ; i++ )
                    for ( j=0 ; j<n ; j++ )
                        B[i*n+j] = A[i*n+j];
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name1);
#endif
            d1[n] = (t1-t0)/REPEAT;

            /* basic w/ stride-1 stores */
#ifdef HPM
            HPM_Start(name2);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
                for ( i=0 ; i<n ; i++ )
                    for ( j=0 ; j<n ; j++ )
                        B[i*n+j] = A[j*n+i];
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name2);
#endif
            d2[n] = (t1-t0)/REPEAT;
     
            /* verify */
            for ( j=0 ; j<n ; j++ ) 
                for ( i=0 ; i<n ; i++ )
                    assert( B[i*n+j] == A[j*n+i] );

            /* basic w/ stride-1 loads */
#ifdef HPM
            HPM_Start(name3);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
                for ( j=0 ; j<n ; j++ )
                    for ( i=0 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name3);
#endif
            d3[n] = (t1-t0)/REPEAT;
     
            /* verify */
            for ( j=0 ; j<n ; j++ ) 
                for ( i=0 ; i<n ; i++ )
                    assert( B[i*n+j] == A[j*n+i] );

            /* pragma unroll 4x4 + s1 loads */
#ifdef HPM
            HPM_Start(name4);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel for if(n>OMP_MIN_SIZE) private(i,j)
#endif
                //#pragma unroll(4)
                #pragma unroll_and_jam
                for ( j=0 ; j<n ; j++ )
                    //#pragma unroll(4)
                    #pragma unroll_and_jam
                    for ( i=0 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name4);
#endif
            d4[n] = (t1-t0)/REPEAT;

            /* verify */
            for ( j=0 ; j<n ; j++ ) 
                for ( i=0 ; i<n ; i++ )
                    assert( B[i*n+j] == A[j*n+i] );

            /* manual unroll 4x4 + s1 loads */
#ifdef HPM
            HPM_Start(name5);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel if(n>OMP_MIN_SIZE)
#endif
              {
                n4 = n-(n%4);    /* divisible-by-4 part */
#ifdef OMP
#pragma omp for private(i,j,n4)
#endif
                for ( j=0 ; j<n4 ; j+=4 )
                {
                    for ( i=0 ; i<n4 ; i+=4 )
                    {
                        B[(i  )*n+j  ] = A[(j  )*n+i  ];
                        B[(i  )*n+j+1] = A[(j+1)*n+i  ];
                        B[(i  )*n+j+2] = A[(j+2)*n+i  ];
                        B[(i  )*n+j+3] = A[(j+3)*n+i  ];
                        B[(i+1)*n+j  ] = A[(j  )*n+i+1];
                        B[(i+1)*n+j+1] = A[(j+1)*n+i+1];
                        B[(i+1)*n+j+2] = A[(j+2)*n+i+1];
                        B[(i+1)*n+j+3] = A[(j+3)*n+i+1];
                        B[(i+2)*n+j  ] = A[(j  )*n+i+2];
                        B[(i+2)*n+j+1] = A[(j+1)*n+i+2];
                        B[(i+2)*n+j+2] = A[(j+2)*n+i+2];
                        B[(i+2)*n+j+3] = A[(j+3)*n+i+2];
                        B[(i+3)*n+j  ] = A[(j  )*n+i+3];
                        B[(i+3)*n+j+1] = A[(j+1)*n+i+3];
                        B[(i+3)*n+j+2] = A[(j+2)*n+i+3];
                        B[(i+3)*n+j+3] = A[(j+3)*n+i+3];
                    }
                    for ( i=n4 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
                }
                for ( j=n4 ; j<n ; j++ )
                {
                    for ( i=0 ; i<n4 ; i+=4 )
                    {
                        B[(i  )*n+j] = A[j*n+i  ];
                        B[(i+1)*n+j] = A[j*n+i+1];
                        B[(i+2)*n+j] = A[j*n+i+2];
                        B[(i+3)*n+j] = A[j*n+i+3];
                    }
                    for ( i=n4 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
                }
              }
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name5);
#endif
            d5[n] = (t1-t0)/REPEAT;

            /* verify */
            for ( j=0 ; j<n ; j++ ) 
                for ( i=0 ; i<n ; i++ )
                    assert( B[i*n+j] == A[j*n+i] );

            /* manual unroll 4x4 and vectorize + s1 loads */
#ifdef HPM
            HPM_Start(name6);
#endif
            t0 = getticks();        
            for ( int t=0 ; t<REPEAT ; t++ )
            {
#ifdef OMP
#pragma omp parallel if(n>OMP_MIN_SIZE)
#endif
              {
                n4 = n-(n%4);    /* divisible-by-4 part */
#ifdef OMP
#pragma omp for private(i,j,n4)
#endif
                for ( j=0 ; j<n4 ; j+=4 )
                {
                    for ( i=0 ; i<n4 ; i+=4 )
                    {
                        double a00, a01, a02, a03;
                        double a10, a11, a12, a13;
                        double a20, a21, a22, a23;
                        double a30, a31, a32, a33;

                        double b00, b01, b02, b03;
                        double b10, b11, b12, b13;
                        double b20, b21, b22, b23;
                        double b30, b31, b32, b33;

                        a00 = A[(j  )*n+i  ];
                        a01 = A[(j  )*n+i+1];
                        a02 = A[(j  )*n+i+2];
                        a03 = A[(j  )*n+i+3];
                        a10 = A[(j+1)*n+i  ];
                        a11 = A[(j+1)*n+i+1];
                        a12 = A[(j+1)*n+i+2];
                        a13 = A[(j+1)*n+i+3];
                        a20 = A[(j+2)*n+i  ];
                        a21 = A[(j+2)*n+i+1];
                        a22 = A[(j+2)*n+i+2];
                        a23 = A[(j+2)*n+i+3];
                        a30 = A[(j+3)*n+i  ];
                        a31 = A[(j+3)*n+i+1];
                        a32 = A[(j+3)*n+i+2];
                        a33 = A[(j+3)*n+i+3];

                        b00=a00; b01=a10; b02=a20; b03=a30;
                        b10=a01; b11=a11; b12=a21; b13=a31;
                        b20=a02; b21=a12; b22=a22; b23=a32;
                        b30=a03; b31=a13; b32=a23; b33=a33;

                        B[(i  )*n+j  ] = b00;
                        B[(i  )*n+j+1] = b01;
                        B[(i  )*n+j+2] = b02;
                        B[(i  )*n+j+3] = b03;
                        B[(i+1)*n+j  ] = b10;
                        B[(i+1)*n+j+1] = b11;
                        B[(i+1)*n+j+2] = b12;
                        B[(i+1)*n+j+3] = b13;
                        B[(i+2)*n+j  ] = b20;
                        B[(i+2)*n+j+1] = b21;
                        B[(i+2)*n+j+2] = b22;
                        B[(i+2)*n+j+3] = b23;
                        B[(i+3)*n+j  ] = b30;
                        B[(i+3)*n+j+1] = b31;
                        B[(i+3)*n+j+2] = b32;
                        B[(i+3)*n+j+3] = b33;
                    }
                    for ( i=n4 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
                }
                for ( j=n4 ; j<n ; j++ )
                {
                    for ( i=0 ; i<n4 ; i+=4 )
                    {
                        int a00, a01, a02, a03;
                        int b00, b10, b20, b30; 

                        a00 = A[j*n+i  ];
                        a01 = A[j*n+i+1];
                        a02 = A[j*n+i+2];
                        a03 = A[j*n+i+3];

                        b00=a00;
                        b10=a01;
                        b20=a02;
                        b30=a03;

                        B[(i  )*n+j] = b00;
                        B[(i+1)*n+j] = b10;
                        B[(i+2)*n+j] = b20;
                        B[(i+3)*n+j] = b30;
                    }
                    for ( i=n4 ; i<n ; i++ )
                        B[i*n+j] = A[j*n+i];
                }
              }
            }
            t1 = getticks();        
#ifdef HPM
            HPM_Stop(name6);
#endif
            d6[n] = (t1-t0)/REPEAT;

            /* verify */
            for ( j=0 ; j<n ; j++ ) 
                for ( i=0 ; i<n ; i++ )
                    assert( B[i*n+j] == A[j*n+i] );

#ifdef DEBUG
            if ( n<11 )
            {
                printf( "A: \n" );
                for ( i=0 ; i<n ; i++ )
                {
                    for ( j=0 ; j<n ; j++ ) printf( "%12.1lf" , A[i*n+j]);
                    printf( "\n" );
                }

                printf( "B: \n" );
                for ( i=0 ; i<n ; i++ )
                {
                    for ( j=0 ; j<n ; j++ ) printf( "%12.1lf" , B[i*n+j]);
                    printf( "\n" );
                }
            }
            /* this is just for the neurotic person who cannot wait until the end for data */
            double c = 1.0 / d0[n];
            fprintf( stderr , "%4d %8llu %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) \n" , 
                                n , d0[n] , d1[n] , c*d1[n] , d2[n] , c*d2[n] , d3[n] , c*d3[n] , d4[n] , c*d4[n] , d5[n] , c*d5[n] , d6[n] , c*d6[n] );
 
            free(B);
            free(A);
            fflush( stderr );
#endif
        }

        /* print analysis */
        printf( "# timing in cycles (ratio relative to memcpy) \n" );
        printf( "%4s %8s %16s %16s %16s %16s %16s %16s \n" , "# n" , name0 , name1 , name2 , name3 , name4 , name5 , name6);
        for ( int n=min ; n<max ; n+=inc)
        {
            double c = 1.0 / d0[n];
            printf( "%4d %8llu %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) %8llu (%5.1lf) \n" , 
                      n , d0[n] , d1[n] , c*d1[n] , d2[n] , c*d2[n] , d3[n] , c*d3[n] , d4[n] , c*d4[n] , d5[n] , c*d5[n] , d6[n] , c*d6[n] );
        }

        printf( "# ...the end \n" );
        fflush( stdout );

        free(d6);
        free(d5);
        free(d4);
        free(d3);
        free(d2);
        free(d1);
        free(d0);
    }
 
#ifdef HPM
    HPM_Print_Flops();
    HPM_Print();
#endif

#ifdef MPI
    rc = MPI_Finalize();
    assert( rc == MPI_SUCCESS );
#endif

    return 0;
}
</pre>

=== hpm.h ===
You can get this file from <tt>/soft/apps/UPC/include/hpm.h</tt> on Surveyor (maybe Intrepid as well).
<pre>
#if defined(__cplusplus)
extern "C" {
#endif

#ifdef __bgp__
void HPM_Init(void);                                   /*   initialize the counters          */
void HPM_Start(char *label);                           /*   start counting                   */
void HPM_Stop(char *label);                            /*   stop  counting                   */
void HPM_Print(void);                                  /*   print counter values and labels  */
void HPM_Print_Flops(void);                            /*   print flops                      */
void HPM_Print_Flops_Agg(void);                        /*   print aggregate flops file       */
void HPM_Flops(char *label, float f0, float f1 );      /*   return flops                     */
#else
#error This header file must be use on Blue Gene/P.
#endif

#if defined(__cplusplus)
}
#endif
</pre>

=== Makefile ===
<pre>
ifdef FRONTEND
    CC=xlc_r
    CFLAGS=-g -O5 -qhot -qipa=list="transpose.x.lst" -qlanglvl=stdc99 -qreport
    OMPFLAGS=-qsmp=omp -DOMP
    LIBS=safemalloc.o
endif
ifdef BGP
    CC=mpixlc_r
    CFLAGS=-g -O5 -qhot -qipa=list="transpose.x.lst" -qtune=450 -qarch=450d -qlanglvl=stdc99 -qreport -DMPI -DHPM
    OMPFLAGS=-qsmp=omp -DOMP
    HPM=-L/soft/apps/UPC/lib -lhpm
    LIBS=$(HPM) safemalloc.o
endif
ifdef LAPTOP
    CC=gcc
    CFLAGS=-g -O3 -std=c99 -fopenmp -ftree-vectorize -msse -msse2 -msse3 -ffast-math
#    CC=icc
#    CFLAGS=-g -std=c99 -O2 -openmp
    OMPFLAGS=-DOMP
    LIBS=safemalloc.o
endif

all: transpose.x transpose-omp.x

safemalloc.o: safemalloc.c safemalloc.h
	$(CC) $(CFLAGS) -c safemalloc.c -o safemalloc.o

transpose.x: transpose.c safemalloc.o
	$(CC) $(CFLAGS) transpose.c $(LIBS) -o transpose.x

transpose-omp.x: transpose.c safemalloc.o
	$(CC) $(CFLAGS) $(OMPFLAGS) transpose.c $(LIBS) -o transpose-omp.x

ifdef BGP
submit: all
		qsub --mode smp -n 1 -t 55 --env OMP_NUM_THREADS=1 ./transpose.x 1 550 1
		qsub --mode smp -n 1 -t 55 --env OMP_NUM_THREADS=4 ./transpose-omp.x 1 550 1
		qsub --mode smp -n 1 -t 55 --env OMP_NUM_THREADS=1 ./transpose.x 16 3072 16
		qsub --mode smp -n 1 -t 55 --env OMP_NUM_THREADS=4 ./transpose-omp.x 16 3072 16
else
submit: all
	OMP_NUM_THREADS=1 ./transpose.x     1> transpose.out     2> transpose.err
	OMP_NUM_THREADS=2 ./transpose-omp.x 1> transpose-omp.out 2> transpose-omp.err
endif

clean:
	rm -f *.o 

realclean: clean
	rm -f *.x *.lst

</pre>

=== safemalloc.h ===
<pre>
#include <stdio.h>
#include <stdlib.h>
#include <assert.h>

int posix_memalign(void **memptr, size_t alignment, size_t size);

#define ALIGNMENT 128

void * safemalloc(int n);
</pre>


=== safemalloc.c ===
<pre>
#include "safemalloc.h"

void * safemalloc(int n) 
{
    //void * ptr = malloc( n );
    int rc;
    void * ptr;
    rc = posix_memalign( &ptr , ALIGNMENT , n );

    if ( ptr == NULL )
    {
        fprintf( stderr , "%d bytes could not be allocated \n" , n );
        exit(1);
    }

    return ptr;
}
</pre>

== Exercise ==

See [https://svn.mcs.anl.gov/repos/a1/trunk/benchmarks/bgp/ https://svn.mcs.anl.gov/repos/a1/trunk/benchmarks/bgp/] and the XL BGP vector intrinsics documentation ([[Media:intrinsics.pdf]]) for an example of double-hummer intrinsics and add them to the vectorized version of matrix transpose.
