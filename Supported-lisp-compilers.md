**The following compilers have been tested and found to work as expected:**
 - Steel Bank Common Lisp (SBCL) 1.3.7, for which the following workarounds are in place:
  * (fix submitted) [external-program lacks a function to wait for a process](https://github.com/sellout/external-program/issues/30)
 - Clozure CL (CCL) 1.11, for which the following workarounds are in place:
  * (reported) [external-program:signal-process will signal an error if the process has exited](https://github.com/sellout/external-program/issues/32)

**The following compilers currently cannot be supported:**
 - Embeddable Common-Lisp (ECL), for the following reasons:
  * (showstopper) [lacks a function to terminate a process (or more generally send signals)](https://gitlab.com/embeddable-common-lisp/ecl/issues/269)
  * (showstopper) [Obscure problem with `asdf:program-op` and UIOP](https://github.com/svetlyak40wt/test-ecl-crash)
  * (annoying) [Function to wait for a process to terminate does not work](https://gitlab.com/embeddable-common-lisp/ecl/issues/268)
 - ManKai Common Lisp (MKCL), for the following reasons:
  * (showstopper) lacks a function to query a process for its status
  * (showstopper) bundled ASDF is too old
  * (annoying) lacks a function that waits for a process to terminate
  * (fix submitted) [no external-program support](https://github.com/sellout/external-program/pull/34)
 - CMU Common Lisp (CMUCL), for the following reasons:
  * (showstopper) [command line arguments are frozen at compile-time](https://bugs.launchpad.net/asdf/+bug/1607988)
  * (annoying) [external-program:start is broken](https://github.com/sellout/external-program/issues/12)
 - CLISP, for the following reasons:
  * (showstopper) bundled ASDF is too old
 - GNU Common Lisp (GCL), for the following reasons:
  * (annoying) `(in-package :cl-user)` works but not `(in-package #:cl-user)` (thereby breaking quicklisp)
  * (annoying) `(cl:cons 1 2)` works but not `(cl:in-package :cl-user)` (thereby breaking quicklisp)
  * ...