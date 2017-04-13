**The following compilers have been tested and found to work as expected:**
 - Clozure CL (CCL) 1.11
 - LispWorks 6.1
 - Steel Bank Common Lisp (SBCL) 1.3.9

**The following compilers currently cannot be supported:**
 - Embeddable Common-Lisp (ECL), ManKai Common Lisp (MKCL), for the following reasons:
   * Issues building a standalone executable.
 - CMU Common Lisp (CMUCL), for the following reasons:
   * [command line arguments are frozen at compile-time](https://bugs.launchpad.net/asdf/+bug/1607988)
 - CLISP, for the following reasons:
   * asynchronous processes cannot be interacted with.