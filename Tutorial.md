# Manticore Tutorial

The aim of this tutorial is to show how to use Manticore to automatically find bugs in smart contracts.

The first part introduces a set of the basic features of Manticore: running under Manticore and manipulating smart contracts through API, getting throwing path, adding constraints.
The second part is exercise to solve.

**Table of contents:**
- [Requirements](#requirements)
- [Running under Manticore](https://github.com/roleengineer/manticore/wiki/Tutorial:-Running-under-Manticore)
- [How to get throwing path](https://github.com/roleengineer/manticore/wiki/Tutorial:-Getting-Throwing-Path)
- [How to add constraints](https://github.com/roleengineer/manticore/wiki/Tutorial:-Adding-Constraints)
- [Exercise](https://github.com/roleengineer/manticore/wiki/Tutorial:-Exercise)

Join the team on Slack at: https://empireslacking.herokuapp.com/ #ethereum

## Requirements

- Basic Python Knowledge
- Docker container

All the material of this tutorial is included in our [eth-security-toolbox](https://github.com/trailofbits/eth-security-toolbox). Run:
```         
$ docker pull trailofbits/eth-security-toolbox
$ docker run -it trailofbits/eth-security-toolbox
```

The examples and the exercises are inspired from our [TruffleCon workshop](https://github.com/trailofbits/publications/tree/master/workshops/Automated%20Smart%20Contracts%20Audit%20-%20TruffleCon%202018).
Once in the docker, run:
```
cd "/home/ethsec/workshops/Automated Smart Contracts Audit - TruffleCon 2018/manticore"
```
