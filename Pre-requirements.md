
1. **Python 3** (https://www.python.org/). Barapost is tested on Python interpreter version 3.8.0.

  Barapost won't work on Python 2X, please, use Python 3X.

2. **BLAST+** toolkit is used by "barapost.py" for building a database and aligning.

   It can be downloaded here: ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/

   **Installation:**

   - Linux: download tarball, unpack it and add `bin/` directory from unpacked tree to `PATH` variable.
     (this should also work for macOS, but I have not checked it)

   - Windows: download `.exe` executable, run it and follow installation. Do not forget to add "BLAST+" to `PATH` during installation (you will see corresponding checkbox at one of installation steps).

   "barapost.py" has been tested on Linux and Windows with BLAST+ version 2.9.0.

3. [**h5py**](https://www.h5py.org/) Python package is used by "fastQA5-sorter.py" for sorting FAST5 files.

   This package is not necessary if you don't intend to sort FAST5 files.

   To build `h5py`, `libhdf5-dev` is in turn required.

   **Installation**:

   - Linux (assumming that your packet manager is `apt` and you use `pip3` to install Python side packages):
     ```
     apt install libhdf5-dev
     pip3 install h5py
     ```

   Sorting FAST5 files have been tested only on Linux (`h5py` version 2.10.0 was used).