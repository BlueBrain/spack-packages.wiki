Benchmarking coreneuron and neuron.
===


Compilation
---

two packages to install with spack:
   -- neuronperfmodels that install neuron with data generation for coreneuron
   -- coreneuron that install itself and will be used by neuronperfmodels

### Before anything
clean up:

```
spack uninstall --all -R neuron
```

### 1) GPU target

```
spack install -v coreneuron@perfmodels +gpu %pgi ^cuda@6.0
spack install -v coreneuron@perfmodels ~gpu %pgi
spack install -v neuronperfmodels@neuron ^neuron +shared +coreneuron %pgi
```

### 2) Intel target

```
spack install -v neuronperfmodels@neuron ^neuron +shared +coreneuron %intel ^intelmpi
spack install -v coreneuron@perfmodels %intel ^intelmpi
```

### 3) Intel KNL target

```
spack install -v neuronperfmodels@neuron ^neuron +shared +coreneuron +knl +cross-compile %intel
spack install -v coreneuron@perfmodels +knl %intel
```
or if intel compiler complains about dynamic libraries:
```
spack install -v neuronperfmodels@neuron ^neuron -shared +coreneuron +knl +cross-compile %intel ^reportinglib +static
```


Test Generation
---
in ~/tmp:

```
git clone ssh://bbpcode.epfl.ch/user/kumbhar/nrnperfbench
```

```
cd ~/tmp/nrnperfbench
./nrnbenchmarker.py --bbpviz --no-profile

```

Exectution
---

```
salloc -A proj16 -I -N 1 -n 32  --overcommit --time=6:00:00 -p exception

cd ~/tmp/nrnperbench/
bash /gpfs/bbp.cscs.ch/home/fouriaux/tmp/nrnperfbench/benchmark/2017-11-02-17_27__large-lugano-bgq/jobs/job_submitter.sh
```


Check Execution results
---
```
find . -name "*.log" | xargs grep Solve
```