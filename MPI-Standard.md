# Overview =

This is Jeff's TODO list for the MPI Forum, as opposed to any implementation.  For that, see [[MPICH]].

## MPI Forum

* [http://meetings.mpi-forum.org/Meeting_details.php Meeting details]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/wiki Working groups]
* [http://lists.mpi-forum.org/ Mailing lists]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/query?status=!closed&reporter=jhammond Tickets I reported]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/query?status=!closed&cc=~jhammond Active tickets I follow]

[https://svn.mpi-forum.org/trac/mpi-forum-web/wiki/MPI3Hybrid Hybrid Working Group]

# RMA and Other Improvements for Asynchrony

## RMA Enhancements

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/369 RMA <tt>same_disp</tt> key (#369)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/396 RMA needs new assertions for passive-target epochs (#396)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/397 extend the use of <tt>MPI_WIN_SHARED_QUERY</tt> to all windows (#397)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/398 request-based remote completion for RMA (#398)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/399 generalize <tt>same_op_no_op</tt> and allow user to specify all ops to be used (#399)]

## Generalized Requests and Active Messages

* [https://svn.mpi-forum.org/trac/mpi-forum-web/wiki/Proposal MPICH-style generalized requests]
* Active messages were DOA in MPI 3.0 due to priority of RMA.  Now that RMA is done, maybe we can achieve something useful here.

# Datatypes and Reductions

## Better Reductions

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/34 Extend predefined MPI_Op's to user defined datatypes composed of a single, predefined type (#34)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/338 <tt>MPI_Accumulate</tt>-style Behavior For Predefined Reduction Operations (#338)] - closely related to #34
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/353 <tt>MPI_Reduce_local</tt> symmetry w.r.t. <tt>MPI_IN_PLACE</tt> (#353)] - withdrawn (pointless)
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/407 receive and reduce - new p2p function (#407)] - See https://svn.mpi-forum.org/trac/mpi-forum-web/wiki/PtpWikiPage/notes-2014-02-03

## New Built-in Types

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/318 New quad precision predefined data types (#318)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/319 Longer types for use with <tt>MPI_MINLOC</tt> and <tt>MPI_MAXLOC</tt> (#319)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/342 <tt>MPI_{MAX,MIN}LOC</tt> needs to work with more pairs (#342)] (redundant with #319)

## Datatype Functions

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/356 Clarify what functions can be called on uncommitted datatypes (#356)] 
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/382 MPI datatype info keys (#382)]

# Other

## Info Objects

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/370 Support for integer info keys (#370)] - Better to have general type support.

## Comm_split types

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/372 Add <tt>Comm_split_typed</tt> keys other than SHARED (#372)] - See notes in my printed copy of MPI-3.0 as well.
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/297 <tt> MPI_COMM_TYPE_NEIGHBORHOOD</tt> (#297)].  Closely related to 372.

## Thread Support

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/352 Trivial text fix in <tt>MPI_Init_thread</tt> (#352)]
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/357 Always thread-safe query functions (#357)] - This is still being debated in the Hybrid WG.
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/371 Require <tt>MPI_THREAD_MULTIPLE</tt> (#371)] - Unlikely to pass any time soon.
* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/373 Generalize thread-per-comm to thread-per-object (#373)] - Seems unlikely to pass any time soon.

## Subsetting on Communicators

* [https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/381 Communicator info keys (#381)] - Performance-oriented disabling of wildcards on communicators.

## Memory Allocation

* <tt>MPI_Alloc_mem</tt> could use some info arguments (e.g. "allocate at this address if possible").
