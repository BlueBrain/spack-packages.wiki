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

```
spack bootstrap
```

#### Install MVAPICH2 and OSU Benchmark

```
spack install mvapich2 fabrics=mrail threads=multiple process_managers=hydra

# now OSU benchmark dependent on above

spack install osu-micro-benchmarks ^mvapich2 fabrics=mrail threads=multiple process_managers=hydra
```

#### Load module and test

```
source spack/share/spack/setup-env.sh

module av

module load osu-micro-benchmarks/5.3-gcc-5.4.0

mpirun -n 2 
```