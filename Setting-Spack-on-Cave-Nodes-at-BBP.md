#### Clone Spack Repositories

```
BASE_DIR=$HOME/workarena/systems/cave/software/sources
mkdir -p $BASE_DIR && cd $BASE_DIR

git clone https://github.com/pramodskumbhar/spack.git
git clone https://github.com/pramodskumbhar/spack-packages.git

source spack/share/spack/setup-env.sh

# copy config files
mkdir -p $HOME/.spack/linux
cp spack-packages/sysconfigs/bbpcave/*  $HOME/.spack/linux/
```

#### Bootstrap 

Basic packages like `environment-modules` is missing, initialise Spack to setup those:

```
spack bootstrap
```

#### Install MVAPICH2 and OSU Benchmark

```
spack install mvapich2 fabrics=mrail threads=multiple process_managers=hydra

# sou micro benchmark dependent on above mvapich2

spack install osu-micro-benchmarks ^mvapich2 fabrics=mrail threads=multiple process_managers=hydra
```

Check installed packages :

```
source spack/share/spack/setup-env.sh

# location 
$ spack find -p
==> 6 installed packages.
-- linux-ubuntu16.04-x86_64 / gcc@5.4.0 -------------------------
    bison@3.0.4                 /usr
    environment-modules@3.2.10  /home/kumbhar/spack_home/install/cave/gcc-5.4.0/environment-modules-3.2.10-rq4merpt
    libpciaccess@0.13.5         /usr
    mvapich2@2.2                /home/kumbhar/spack_home/install/cave/gcc-5.4.0/mvapich2-2.2-za6hj342
    osu-micro-benchmarks@5.3    /home/kumbhar/spack_home/install/cave/gcc-5.4.0/osu-micro-benchmarks-5.3-t5dixgk2
    tcl@8.6                     /usr

# generated modules
$ module avail

---------------------------------------- /home/kumbhar/spack_home/install/cave/tcl/linux-ubuntu16.04-x86_64 -----------------------------------------
mvapich2/2.2-gcc-5.4.0             osu-micro-benchmarks/5.3-gcc-5.4.0
```

#### Test Modules

```
$ export MODULEPATH=/home/kumbhar/spack_home/install/cave/tcl/linux-ubuntu16.04-x86_64
$ module avail

---------------------------------------- /home/kumbhar/spack_home/install/cave/tcl/linux-ubuntu16.04-x86_64 -----------------------------------------
mvapich2/2.2-gcc-5.4.0             osu-micro-benchmarks/5.3-gcc-5.4.0


$ module load osu-micro-benchmarks/5.3-gcc-5.4.0
Autoloading mvapich2/2.2-gcc-5.4.0

# on cave1 (same node)
$ mpirun -n 2 $OSU_MICRO_BENCHMARKS_ROOT/libexec/osu-micro-benchmarks/mpi/pt2pt/osu_latency_mt
# OSU MPI Multi-threaded Latency Test v5.3
# Size          Latency (us)
0                       3.89
1                       3.10
2                       3.20
4                       3.00
8                       2.82
..


# other nodes

$ mpirun -n 2 -hosts cave2,cave3 $OSU_MICRO_BENCHMARKS_ROOT/libexec/osu-micro-benchmarks/mpi/pt2pt/osu_latency_mt
# OSU MPI Multi-threaded Latency Test v5.3
# Size          Latency (us)
0                      13.48
1                      10.21
2                       3.62
4                       7.28
8                       7.75
16                      7.45
32                     12.19
```