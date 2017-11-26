## Why does Unicycler take so long to finish?

Unicycler has never been especially fast, but there are a couple reasons it might be extra slow: too few threads or too many reads. See [this issue thread](https://github.com/rrwick/Unicycler/issues/70#issuecomment-347042315) for some tips on improving run times.


## How can I compile Racon on a Mac?

I had issues with using Clang (the compiler that comes with Xcode) and instead had to use GCC. See [this issue thread](https://github.com/rrwick/Unicycler/issues/69#issuecomment-347044040) for how I got around the problem.