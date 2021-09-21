Issues when compiling R:

- Intel [link advisor](#https://software.intel.com/content/www/us/en/develop/tools/oneapi/components/onemkl/link-line-advisor.html?wapkw=(Intel+64+and+IA-32+Architectures+Software+Developer)) recommends `-DMKL_ILP64` for Cflags and `-i8` for fortran flags, but these cause a compile error `ifort and icc -std=gnu99 "disagree on int and double"`

- The following (using code advised for static linking) compiles but sessionInfo() displays default blas (not MKL).
	```
	source /opt/intel/oneapi/setvars.sh

	export CC="icc"
	export CXX="icpc"
	export F77="ifort"
	export FC="ifort"
	export AR="xiar"
	export LD="xild"

	export CFLAGS="-I${MKLROOT}/include -fPIC -qopenmp -O3 -ipo -xHost -multiple-processes=8"
	export CXXFLAGS="-I${MKLROOT}/include -fPIC -qopenmp -O3 -ipo -xHost -multiple-processes=8"
	export FFLAGS="-I${MKLROOT}/include -fPIC -qopenmp -O3 -ipo -xHost -multiple-processes=8"
	export FCFLAGS="-I${MKLROOT}/include -fPIC -qopenmp -O3 -ipo -xHost -multiple-processes=8"
	export LDFLAGS="-qopenmp"

	MKL_LIB_PATH="${MKLROOT}/lib/intel64/"
	MKL=" -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_ilp64.a ${MKLROOT}/lib/intel64/libmkl_intel_thread.a ${MKLROOT}/lib/intel64/libmkl_core.a -Wl,--end-group -liomp5 -lpthread -lm -ldl"


	./configure --prefix=/home/staff/myoung3/Rinst --enable-R-static-lib --with-blas="$MKL" --with-lapack --with-x=no --enable-memory-profiling --disable-BLAS-shlib
	make
	make install
	```

from the log

```
 ifort -c -I/opt/intel/oneapi/mkl/2021.3.0/include -fPIC -qopenmp -O3 -ipo -xHost -multiple-processes=8  conftest.F >&5
conftest.F(3): error #5082: Syntax error, found END-OF-STATEMENT when expecting one of: ( : % [ . = =>
       choke me

```