Coming to the functionality, we have the API and the CLI.

### What does the API do?
1. The main entry point for our API is the ``find()`` method. You can pass in both file/directory paths and the pattern to be searched for.
2. If you provide a directory path, it will go ahead and do a ``os.walk`` and brings out all the files in that directory path.
3. While searching for the pattern,
    * It avoids all the non-readable files:
        * Audio files.
        * Video files.
        * Image files.
        * Some of the kernel based files such as the files under ``/proc`` in ``Ubuntu/Linux.``
    * It reads the file line by line so that we can avoid saving the whole file in the memory (which of course will be memory issue for huge files).
4. This whole process runs concurrently. As in, the API allots thread for each file to be searched and once the search is complete, the thread comes and joins back in the main process.
5. I personally have tested the performance and the issues are ``None`` for me atleast. You can find my performance analysis in the Performance Analysis page. If you face any of the performance issues, please report it at [finder/issues](https://github.com/bharadwajyarlagadda/finder/issues).
6. The data from the API looks something similar to the data which was provided at [finder/schema](https://github.com/bharadwajyarlagadda/finder/wiki/Schema). The output fields are also explained in the same page.
7. The output data is a JSON-encoded string and it is generated only when ``finder`` finds tha pattern in a given file.


### What does the CLI do?
The command line interface is a wrapper around the API. More information is provided at [finder/cli](https://github.com/bharadwajyarlagadda/finder/wiki/CLI).
