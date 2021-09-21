Issues when compiling R:

Intel [link advisor](#https://software.intel.com/content/www/us/en/develop/tools/oneapi/components/onemkl/link-line-advisor.html?wapkw=(Intel+64+and+IA-32+Architectures+Software+Developer)) recommends `-DMKL_ILP64` for Cflags and `-i8` for fortran flags, but these cause a compile error `ifort and icc -std=gnu99 "disagree on int and double"`