Installation steps:

```bash
set -x
set -e

mkdir -p HBP
cd HBP
export HOME=`pwd`
rm -rf $HOME/.spack

git clone --depth 1 https://github.com/pramodskumbhar/spack.git -b stable
git clone --depth 1 https://github.com/pramodskumbhar/spack-packages.git -b stable

export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

spack repo add --scope site ./spack-packages


mkdir -p $SPACK_ROOT/etc/spack/defaults/linux/
cp spack-packages/sysconfigs/marconi/*  $SPACK_ROOT/etc/spack/defaults/linux/

module load env-knl
module load intel/pe-xe-2017--binary
module load intelmpi/2017--binary

spack install --dirty -v neurodamus@hippocampus +special ^neuron@develop -python +cross-compile


# if python enabled
module load python/2.7.12
spack install --dirty -v neurodamus@hippocampus +special ^neuron@develop +python +cross-compile
```

In order to test :

```bash
cd /marconi_work/HBP_CDP2_it/pkumbhar/60N_68n
qsub -q knlroute@knl1 sim_marconi.sh
```

Job scipt looks like:

```bash
#!/bin/bash
#PBS -A HBP_CDP2_it_0
#PBS -m b
#PBS -M pramod.s.kumbhar@gmail.com
#PBS -l walltime=2:00:00
#PBS -l select=60:ncpus=68:mpiprocs=68:mem=86GB:mcdram=cache:numa=quadrant

module load env-knl
module load intel/pe-xe-2017--binary
module load intelmpi/2017--binary

export MODULEPATH=/marconi/home/userexternal/pkumbhar/HBP/install/knl/tcl/linux-centos7-x86_64:$MODULEPATH
module load neurodamus/hippocampus-intel-intelmpi

export I_MPI_DEBUG=5
cd /marconi_work/HBP_CDP2_it/pkumbhar/60N_68n

mpirun special -mpi -NFRAME 1000 $HOC_LIBRARY_PATH/initWithMemStats.hoc
```

> P.S. For KNL we should add `+knl` variant to NEURON