
Here are brief instructions to setup Spack on BBP BG-Q systems in Lugano.

#### Clone Repositories and Setup PATH ####

This configuration setup is done only once. Below we clone Spack related repositories and setup necessary environmental variables:

```bash
mkdir -p $HOME/spack_home
cd $HOME/spack_home

git clone https://github.com/pramodskumbhar/spack.git
git clone https://github.com/pramodskumbhar/spack-packages.git -b lugano_sysconfigs

# add bap package repository
source spack/share/spack/setup-env.sh
spack repo add --scope site ./spack-packages
```

Add following to `$HOME/.bashrc`:

```
source $HOME/spack_home/spack/share/spack/setup-env.sh
```

Now copy system specific configurations for bg-q:
```
mkdir -p $HOME/.spack/bgq
cp spack-packages/sysconfigs/bbpbgq/* $HOME/.spack/bgq/
```

With this, we should have `spack` command in path : 

```
$ spack arch
bgq-cnk-ppc64

$ spack list neuro
==> 5 packages.
coreneuron  neurodamus  neuron  neuron-nmodl  neuronperfmodels
```

#### Installing Packages ####

Once Spack is setup, we can start installing packages. We can first check what versions of neurodamus are available using `spack info` command:

```
$ spack info neurodamus
Package:   neurodamus

Description:
    Library of channels developed by Blue Brain Project, EPFL

Homepage: ssh://bbpcode.epfl.ch/sim/neurodamus/bbp

Tags:
    None

Preferred version:
    master               [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp

Safe versions:
    simplification       [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    plasticitymapping    [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    plasticity           [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    parspike             [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    master               [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    hippocampus          [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    gpu                  [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp
    coreneuron           [git] ssh://bbpcode.epfl.ch/sim/neurodamus/bbp

Variants:
    Name [Default]    Allowed values    Description


    profile [off]     True, False       Enable profiling using Tau
    special [on]      True, False       Compile & create special using
                                        nrnivmodl
 ....
```

We can check how specific package will be installed using `spack spec` command. For example:

```bash
$ spack spec neurodamus@master
Input spec
--------------------------------
neurodamus@master

Normalized
--------------------------------
neurodamus@master

Concretized
--------------------------------
neurodamus@master%xl@12.1~profile+special arch=bgq-cnk-ppc64
    ^hdf5@1.8.15%xl@12.1+cxx~debug+fortran+mpi+pic+shared~szip~threadsafe arch=bgq-cnk-ppc64
    ^mpich@3.2%xl@12.1+hydra+pmi+romio~verbs arch=bgq-cnk-ppc64
    ^neuron@develop%xl@12.1~coreneuron+cross-compile+mpi~profile+python~rx3d+shared arch=bgq-cnk-ppc64
        ^autoconf@system%xl@12.1 arch=bgq-cnk-ppc64
        ^automake@system%xl@12.1 arch=bgq-cnk-ppc64
        ^bison@system%xl@12.1 arch=bgq-cnk-ppc64
        ^flex@system%xl@12.1+lex arch=bgq-cnk-ppc64
        ^libtool@system%xl@12.1 arch=bgq-cnk-ppc64
        ^pkg-config@0.23%xl@12.1+internal_glib arch=bgq-cnk-ppc64
        ^python@2.6.7%xl@12.1+shared~tk~ucs4 arch=bgq-cnk-ppc64
    ^reportinglib@develop%xl@12.1 build_type=RelWithDebInfo ~profile~static arch=bgq-cnk-ppc64
        ^cmake@3.3.2%xl@12.1~doc+ncurses+openssl+ownlibs~qt arch=bgq-cnk-ppc64
    ^zlib@1.2.3%xl@12.1+pic+shared arch=bgq-cnk-ppc64
```


We can now install neurodamus master branch using `spack install` command (use `-v` to get verbose output from installation):

```
$ spack install neurodamus@master
==> zlib@1.2.3 : externally installed in /gpfs/bbp.cscs.ch/apps/bgq/external/zlib/zlib-1.2.3/install
==> zlib@1.2.3 : already registered in DB
==> hdf5@1.8.15 : externally installed in /gpfs/bbp.cscs.ch/apps/bgq/external/hdf5/hdf5-1.8.15-patch1/install
==> hdf5@1.8.15 : already registered in DB
.....
==> Installing neuron
==> Trying to clone git repository: https://github.com/nrnhines/nrn
==> No checksum needed when fetching with git
==> Already staged neuron-develop-6ioq2dzxp7gsjl5fx73igutzu2vxryae in /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/spack/var/spack/stage/neuron-develop-6ioq2dzxp7gsjl5fx73igutzu2vxryae
==> Ran patch() for neuron
==> Building neuron [Package]
==> Executing phase: 'install'
....
```

We can check installed packages using `spakc find` comamnd. One can use `-p` option to show the paths :

```
$ spack find -p
==> 14 installed packages.
-- bgq-cnk-ppc64 / xl@12.1 --------------------------------------
    autoconf@system       /usr
    automake@system       /usr
    bison@system          /usr
    ...
    neurodamus@master     /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/xl-12.1/neurodamus-master-f6fdnmeh
    neuron@develop        /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/xl-12.1/neuron-develop-6ioq2dzx
    python@2.6.7          /gpfs/bbp.cscs.ch/apps/bgq/external/python/python-2.6.7/install/python2.6.7-20131119
    reportinglib@develop  /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/xl-12.1/reportinglib-develop-4dkagqeo
   ...
```

We can load now neurodamus using `spack load` command:

```
$ spack load neurodamus@master

$ which special
~/spack_home/install/bgq/xl-12.1/neurodamus-master-f6fdnmeh/powerpc64/special

```

Spack automatically generates module files, you can check available modules (we might need to do `source ~/.bashrc` first time):

```
$ module av

------------------ /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/tcl/bgq-cnk-ppc64 ---------------------
neurodamus/master-xl-python-f6fd
neuron/develop-xl-python-6ioq
reportinglib/develop-xl-4dka
```

 Same way we can install different branches of neurodamus as:


```
spack install neurodamus@master
spack install neurodamus@coreneuron
spack install neurodamus@plasticity
spack install neurodamus@hippocampus
```

Sometime we want to build neurodamus using neuron without python:

```
spack install neurodamus@master +special ^neuron -python
```

For Giuseppe, on MIRA we are using specific branch of reportinglib (for gather mapping). We have special version name `plasticitymapping` in neurodamus. We can install it using:

```
spack install neurodamus@plasticitymapping
```

One can check how this version will be built using:

```
$ spack spec neurodamus@plasticitymapping
Input spec
--------------------------------
neurodamus@plasticitymapping

Normalized
--------------------------------
neurodamus@plasticitymapping

Concretized
--------------------------------
neurodamus@plasticitymapping%xl@12.1~profile+special arch=bgq-cnk-ppc64
    ...
    ^neuron@develop%xl@12.1~coreneuron+cross-compile+mpi~profile+python~rx3d+shared arch=bgq-cnk-ppc64
    ... 
    ^reportinglib@mapping%xl@12.1 build_type=RelWithDebInfo ~profile~static arch=bgq-cnk-ppc64
```

And reportinglib mapping version is defined as:

```
version('mapping', git=url, branch='sandbox/king/gatherMappingREP-31')
```

### Changing Installaion Path ####

Installation paths are set in `$HOME/.spack/bgq/config.yaml` :

```
$ cat $HOME/.spack/bgq/config.yaml
config:
  install_tree: ~/spack_home/install/bgq/
  module_roots:
    tcl: ~/spack_home/install/bgq/tcl/
    lmod: ~/spack_home/install/bgq/lmod/
```

If we want to provide installation to someone else to test, we can change `~/spack_home/install/bgq` to some different directory. With this, other users just have to add MODULEPATH entry as:

```
export MODULEPATH=MY_NEW_PATH/install/bgq/tcl/:$MODULEPATH
```

And now new modules will be available.


### Adding New Version  ####

If we want to add new version of package, say neurodamus, we can use `spack edit` command:

```
spack edit neurodamus
```

It will open `package.py` of neurodamus where we can add new version. For example, we can add following line:

```
version('structuralplasticity',  git=url, branch='sandbox/king/restrictForStructuralPlasticity')
```

And now we can install new version as:

```
spack install neurodamus@structuralplasticity
```

We can find installed neurodamus packages as:

```
$ spack find neurodamus
==> 2 installed packages.
-- bgq-cnk-ppc64 / xl@12.1 --------------------------------------
neurodamus@master  neurodamus@structuralplasticity
```

Or with their path:


```
$ spack find -p neurodamus
==> 2 installed packages.
-- bgq-cnk-ppc64 / xl@12.1 --------------------------------------
    neurodamus@master                /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/xl-12.1/neurodamus-master-f6fdnmeh
    neurodamus@structuralplasticity  /gpfs/bbp.cscs.ch/home/kumbhar/spack_home/install/bgq/xl-12.1/neurodamus-structuralplasticity-ciru6sb6

```

Or, with detailed information about dependencies :

```
$ spack find -d neurodamus
==> 2 installed packages.
-- bgq-cnk-ppc64 / xl@12.1 --------------------------------------
    neurodamus@master
        ^hdf5@1.8.15
        ^mpich@3.2
        ^neuron@develop
            ^python@2.6.7
        ^reportinglib@develop
        ^zlib@1.2.3

    neurodamus@structuralplasticity
        ^hdf5@1.8.15
        ^mpich@3.2
        ^neuron@develop
            ^python@2.6.7
        ^reportinglib@develop
        ^zlib@1.2.3
```

### Adding Local Version  ####

Often we develop/update neurodamus on local directory/filesystem and we need to try/build that version under development. We can add easily such new version. For example, if have have branch `optimized` on gpfs repository:

```
version('testversion',  git='file:////gpfs/bbp.cscs.ch/home/kumbhar/neurodamus', branch='optimized')
```

And we can now install it using :

```
spack install neurodamus@testversion
```

Note that only limitation is that we must commit changes to the specified branch (because spack will clone that branch and un-commited changes won't be used).

### Useful commands ####

- Remove everything :

```
spack uninstall --all
```

- Remove all neurodamus versions, yes to confirm:

```
spack uninstall --all --yes-to-all neurodamus

Or,

spack uninstall -a -y
```

- Remove master version of neurodamus

```
spack uninstall --yes-to-all neurodamus@master
```

- Remove all neuron versions and dependent packages :

```
spack uninstall --dependents --all --yes-to-all neuron

Or,

spack uninstall -R -a -y neuron
```

- Find all packages : 

```
spack find
```

- Find neutron packages with their install path:

```
spack find -p neuron
```

- Check info of specific package, say mod2c:

```
spack info mod2c
```

- Check how specific package will be installed : 

```
spack spec neurodamus@master
```

### Loading modules/packages in job script ###

We can use modules or installation paths, but one can directly use spack commands inside job script:

```
#!/bin/bash -
#SBATCH --job-name="plasticity-coreneuron"
#SBATCH --partition=prod
#SBATCH --nodes=512
#SBATCH --ntasks-per-node=32
#SBATCH --overcommit
#SBATCH --time=6:00:00
#SBATCH --account=proj16
#SBATCH --overcommit

source $HOME/spack_home/spack/share/spack/setup-env.sh
spack load neurodamus@master

time srun special -NFRAME 256 $HOC_LIBRARY_PATH/initWithMemStats.hoc

```


### Delete Spack And All Configurations ###

And finally, if you want remove everything related to Spack, do:

```
rm -rf $HOME/.spack
rm -rf $HOME/spack_home      # change this path if used different directory
```