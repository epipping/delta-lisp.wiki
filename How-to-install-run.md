Trying out delta-lisp can thus go something like this:

1. Install `sbcl` (or another common lisp implementation). E.g. via
```
brew install sbcl
```
with Homebrew on macOS

2. Determine if the version of ASDF you are using is recent enough (find out more [here](https://gitlab.common-lisp.net/epipping/asdf/wikis/faqs#how-can-i-tell-which-version-of-asdf-i-am-running)) and upgrade if necessary (find out more [here](https://gitlab.common-lisp.net/epipping/asdf/wikis/faqs#my-favourite-lisp-implementation-uses-an-old-version-of-asdf-how-do-i-upgrade-regardless)).

```
git clone --recurse-submodules --branch release https://epipping@gitlab.common-lisp.net/asdf/asdf.git
cd asdf
sbcl --load ./tools/asdf-tools install-asdf sbcl
```

3. Install quicklisp, e.g. via

```
curl https://beta.quicklisp.org/quicklisp.lisp -O
sbcl --load quicklisp.lisp
```
and then inside the interactive prompt
```
(quicklisp-quickstart:install)
(ql:add-to-init-file)
```

4. Install quicklisp dependencies, e.g. via
```
sbcl --load mk/install.lisp
```
(this assumes that sbcl was made to load quicklisp
automatically on startup in the previous step).

5. Build the delta-lisp binary, e.g. via
```
sbcl --load mk/build.lisp
```

6. Run delta-lisp on a toy problem to see that it works (the minimal
output should have 146 lines)
```
./delta-standalone ./t/silly/test.sh ./t/silly/input --processes=4 --quiet
wc -l output-minimal
```