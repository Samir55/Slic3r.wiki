## [Zipper](https://github.com/sebastiandev/zipper)
* It contains minizip lib as a submodule. Zipper is built using cmake.
* A wrapper around minizip and It's easy to use. It does use the latest c++11.
* You can zip entire folders, streams, vectors, etc. Also a nice feature is doing everything entirely in memory.
Example of use:
```
Zipper zipper("ziptest.zip");
zipper.add("somefile.txt");
zipper.add("myFolder");
zipper.close();
```
* This repository is an active repository.
NOTE: I've tested it on Mac and it's successfully built.

## [Zip](https://github.com/kuba--/zip)
* It’s built on miniz library which is a single .c file. It's built using cmake.
* This repository is an active repository although I didn't find a recent contributions or main GitHub repository of miniz library. 
NOTE: I've tested it on Mac and it's successfully built.

## [Libzippp](https://github.com/ctabin/libzippp)
* It's built on libzip.
* Disadvantages: Compiling seems a little bit harder than the previous one.


## [Libarchive](https://github.com/libarchive/libarchive) 
Disadvantages: Very big to be included in Slic3r repository