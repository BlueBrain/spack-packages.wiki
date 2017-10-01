## Installing NEURON/NEURODAMUS on JURON

Existing packages/compiler configurations in:

- [packages.yaml](https://github.com/pramodskumbhar/spack-packages/blob/develop/sysconfigs/juron/packages.yaml)
- [compilers.yaml](https://github.com/pramodskumbhar/spack-packages/blob/develop/sysconfigs/juron/compilers.yaml)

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

mkdir -p soft
cd soft

git clone --depth 1 https://github.com/pramodskumbhar/spack.git -b stable
git clone --depth 1 https://github.com/pramodskumbhar/spack-packages.git -b stable

export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

spack repo add --scope site ./spack-packages

mkdir -p $HOME/.spack/linux
cp spack-packages/sysconfigs/juron/*  $HOME/.spack/linux/

# XL compiler can't build shared library
spack spec -I neurodamus@master +special %xl ^neuron@master +python -shared
spack install --dirty  neurodamus@master +special %xl ^neuron@develop +python -shared

# use gcc to build shared library
spack spec -I neurodamus@master +special %gcc ^neuron@master +python +shared
spack install --dirty  neurodamus@master +special %gcc ^neuron@develop +python +shared

```

