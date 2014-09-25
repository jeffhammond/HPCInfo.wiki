DMAPP is a one-sided communication API designed by Cray that looks a lot like [[SHMEM]].  It is the basis for implementing SHMEM as well as the Cray [[UPC]] and [[CAF]] runtimes.

# API Documentation

DMAPP documentation: 
* Version 3103 - [http://docs.cray.com/books/S-2446-3103/S-2446-3103.pdf PDF] [http://docs.cray.com/cgi-bin/craydoc.cgi?mode=View;id=S-2446-3103 HTML]
* Version 4101 - [http://docs.cray.com/books/S-2446-4101/S-2446-4101.pdf PDF] [http://docs.cray.com/cgi-bin/craydoc.cgi?mode=View;id=S-2446-4101 HTML]
* Version 5002 - [http://docs.cray.com/books/S-2446-5002/S-2446-5002.pdf PDF] [http://docs.cray.com/cgi-bin/craydoc.cgi?mode=View;id=S-2446-5002 HTML]
* Version 51 - [http://docs.cray.com/books/S-2446-51/S-2446-51.pdf PDF] [http://docs.cray.com/cgi-bin/craydoc.cgi?mode=View;id=S-2446-51 HTML]
* Version 52 - [http://docs.cray.com/books/S-2446-51/S-2446-52.pdf PDF] [http://docs.cray.com/cgi-bin/craydoc.cgi?mode=View;id=S-2446-52 HTML]

# Example Code

You need to increase the symmetric heap size for these tests to run, e.g. using: <tt>export XT_SYMMETRIC_HEAP_SIZE=400M</tt>

See repo.