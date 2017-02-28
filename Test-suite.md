Built-in test suite
=========

As with any big software software libraries, developing IFEM is a complex process. In particular, IFEM has many application areas, and it is not always easy to know all the consequences of a change you do.

For this reason, IFEM includes a number of helpers to facilitate proper testing. These are all integrated with the build system for simple utilization.

Basic test
----------

The main library, as well as all applications developed at SINTEF Digital using IFEM, has a built-in regression  and unit tests. This will compile and run all tests defined in the 'Test' subfolder of the application. You run this target through

```bash
$ make test
```

Testing a patch series
----------------------
Sometimes, when developing a huge change, you split your changes into a set of patches for better readability and revision control. When doing this, it is easy to unintentionally break the build at some step in the process, something that is highly dis-encouraged since it would make things like [bisecting](http://git-scm.com/book/en/Git-Tools-Debugging-with-Git) the tree much harder. To aid in avoiding this pitfall, the IFEM build system has a built-in 'make check-commits' target. This will run through the patchset, compile it at each level, and run the regression tests.

Using this requires that you use [GIT](http://git-scm.com/) as your revision control system.

By default all commits between the head of the 'trunk' branch and the currently selected branch will be tested. You can control this by the two environment variables

-   'CHECK_BASE' for the base commit
-   'CHECK_HEAD' for the head commit.

To execute this command, you run e.g. run

```bash
$ make check-commits CHECK_BASE=HEAD~1
```

This will check only the last commit (bit useless, you could as-well use the 'make test' target).

On the top level, you also have a target which will checks all application at each commit

```bash
$ make check-commits-all
```

You can control the number of threads used by the CHECK_THREADS environment variable (defaults to 3).

You can do a compile-only test by setting the environment variable CHECK_MODE to 'buildonly'.