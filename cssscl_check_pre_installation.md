The ``cssscl_check_pre_installation.sh`` script will automatically install necessary dependencies and third party software for Ubuntu and Debian distributions.

For all the other Linux distributions see the section **Additional instructions for non-automated installation of third party software necessary for running** ``cssscl`` **package** in the README.rst file. 

**Note:** Run the **cssscl_check_pre_installation.sh** script to check if all third party software is installed (namely pip, plzip, BLAST, jellyfish and mongoDB), the script will also install them if necessary. The script will also check if: python (and python-dev), libxml2-dev, libxslt-dev, gfortran, libopenblas-dev and liblapack-dev are installed. All the third party executables such as blastn, plzip and jellyfish will be installed in the cssscl/src/bin/ directory.  	     
