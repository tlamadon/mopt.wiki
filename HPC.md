Install Rmpi package on HPC

 -  Download Rmpi package: 
(wget http://www.stats.uwo.ca/faculty/yu/Rmpi/download/linux/Rmpi_0.6-1.tar.g)
 -  Load modules for R and openmpi:
module load r openmpi/gcc

 - Install the R package:
R CMD INSTALL Rmpi_0.6-1.tar.gz --configure-args="--with-mpi=/cm/shared/apps/openmpi/gcc/64/current/ --with-Rmpi-type=OPENMPI"

