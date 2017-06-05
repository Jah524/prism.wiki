There is a way to learn model faster.

Prism uses java native-array(e.g. float-array) for its model weight as default.
Then matrix manipulation is performed with its arrays.
Prism provides other way to do it.

You have a choice to use `native-array` with your additional setup outside of the leiningen dependencies.
We provide faster matrix manipulation using [Neanderthal](http://neanderthal.uncomplicate.org/).
`Neanderthal` provides easy way to use intel's MKL library.
See [Neanderthal Instllation](http://neanderthal.uncomplicate.org/articles/getting_started.html#installation) for setup.

I recommend to use `native-array` unless your environment is not satisfied with its requirements.
If you couldn't set up in MacOS, take a look at following section.

...

Now I share how to install `[uncomplicat/neanderthal "0.9.0"]` with `MKL` in my MacOS 10.12 Sierra.
(I also tried to install on Ubuntu 14.04 and got no problem, Sorry for Windows I haven't tried yet.)

Here, I suppose you already install Intel MKL library and got Error like `Library not loaded`.
@rpath has a issue for its security and was disabled, so `neanderthal` couldn't find that libraries.
I tried dirty way to copy `*.dylib` to my `/usr/local/lib`.

```
cp /opt/intel/compilers_and_libraries_2017.2.163/mac/mkl/lib/*.dylib  /usr/local/lib/
```

And also copied `libiomp5.dyib` to `/usr/local/lib`.

``
cp /opt/intel/lib/libiomp5.dylib /usr/local/lib
``

Then it works, well done!
