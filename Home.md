
At one point I was hoping to use icc (intel's C++ compiler) instead of gcc, but apparently icc is not recommended to compile tensorflow: https://github.com/tensorflow/tensorflow/issues/25896

Unfortunately it takes longer than 6 hours to build tensorflow using gcc, so these jobs are getting killed by the github servers. I think the only solution here is to just create a singularity image with the build environment, then try to build the packages locally.

Alternatively you could just try to use intel's [pre-built](https://pypi.org/project/intel-tensorflow-avx512/#history) binaries, but figure out how to get around [this bug](https://github.com/horovod/horovod/issues/3091). Perhaps just renaming the package before installing it will work. If this works out, it's a much faster approach, but you don't have as fine of a control over exactly which architecture is used to compile. In all likelihood the intel built binaries are probably close to optimal though.