1. Download intel MPI at [intel OneAPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library-download.html)
2. Set environment variable `I_MPI_ROOT=C:\Program Files (x86)\Intel\oneAPI\mpi\latest`
3. Add `%I_MPI_ROOT%\bin` to the variable `path`:
```cmd
set path=%path%;%I_MPI_ROOT%\bin
```
4. Uninstall MS-MPI or unset the MS-MPI variables: `MSMPI_BIN`, `MSMPI_INC`, `MSMPI_LIB32`, `MSMPI_LIB64`
5. Remove the directory `build` from the project directory (e.g. `c:\dev\khiops\build`) 
6. Launch visual studio


