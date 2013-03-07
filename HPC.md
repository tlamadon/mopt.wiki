Install Rmpi package on HPC

1.  Download Rmpi package:
wget http://www.stats.uwo.ca/faculty/yu/Rmpi/download/linux/Rmpi_0.6-1.tar.g
2.  Load modules for R and openmpi:
module load r openmpi/gcc
3. Install the R package:
R CMD INSTALL Rmpi_0.6-1.tar.gz --configure-args="--with-mpi=/cm/shared/apps/openmpi/gcc/64/current/ --with-Rmpi-type=OPENMPI"
