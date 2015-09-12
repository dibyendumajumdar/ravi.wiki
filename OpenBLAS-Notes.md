Windows
-------

I had trouble integrating OpenBLAS with LAPACK on Win64 as OpenBLAS defines blasint as 'long long' which doesn't match LAPACK.

These are notes for building OpenBLAS from source.

Useful Links:

* [CBLAS for Windows](https://github.com/arrayfire/arrayfire/wiki/CBLAS-for-Windows)