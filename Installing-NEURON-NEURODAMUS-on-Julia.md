## Installing NEURON/NEURODAMUS on Julia

Existing packages/compiler configurations in:

- [packages.yaml](https://github.com/pramodskumbhar/spack-packages/blob/develop/sysconfigs/julia/packages.yaml)
- [compilers.yaml](https://github.com/pramodskumbhar/spack-packages/blob/develop/sysconfigs/julia/compilers.yaml)

Once SSH key added to bbpcode and with SSH config in place:

```
$ cat ~/.ssh/config

Host bbpcode.epfl.ch
    HostName bbpcode.epfl.ch
    User GASPER_USERNAME
```

Installation script is:

```bash
set -e
set -x

mkdir -p $HOME/HBP/julia
cd $HOME/HBP/julia

git clone --depth 1 https://github.com/pramodskumbhar/spack.git -b develop
git clone --depth 1 https://github.com/pramodskumbhar/spack-packages.git -b develop

export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

spack repo add --scope site ./spack-packages

mkdir -p  $SPACK_ROOT/etc/spack/defaults/linux/
cp spack-packages/sysconfigs/julia/*  $SPACK_ROOT/etc/spack/defaults/linux/

# Intel compiler
spack spec -I neurodamus@hippocampus +special %intel ^neuron@develop +python +shared +cross-compile +knl
spack install neurodamus@hippocampus +special %intel ^neuron@develop +python +shared +cross-compile +knl
```

