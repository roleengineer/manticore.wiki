Welcome to the manticore wiki!

## Documentation
* [Tutorial](Tutorial)
* [HTML API docs](https://manticore.readthedocs.io/en/latest/)
* [Join #manticore on our Slack](https://empireslacking.herokuapp.com)

## Examples

Explore the [examples](https://github.com/trailofbits/manticore/tree/master/examples) directory to find sample binaries and scripts that demonstrate the API.

We recommend starting with the following examples:

* [multiple-styles writeup](https://gist.github.com/ehennenfent/a5ad9746615d1490c618a88b98769c10): demonstrates binary instrumentation
 and symbolic execution
* [introduce_symbolic_bytes.py](https://github.com/trailofbits/manticore/blob/master/examples/script/introduce_symbolic_bytes.py): demonstrates taint analysis
* [Building an exploit](https://github.com/trailofbits/manticore-examples/tree/master/exploit_generation_example): demonstrates crash analysis

More complex examples are also available in the [manticore-examples](https://github.com/trailofbits/manticore-examples) repository

## Bounties

We're happy to offer bounties of $50, $100, or $200 for contributions to Manticore. [Mugs](https://twitter.com/trailofbits/status/849988694526365698) and [stickers](https://twitter.com/trailofbits/status/270978150081650688) are also available.

[Contact us](https://empireslacking.herokuapp.com) for a bounty payout if you:

* Publish a challenge writeup. We'll add you to the list of references on this wiki.
* Implement a new [syscall](wiki/Hacking-on-Manticore#adding-a-syscall) or [instruction](wiki/Hacking-on-Manticore#adding-an-instruction). Help us get coverage of more complex binaries.
* Fix any bug! Try looking through the [easy](https://github.com/trailofbits/manticore/labels/easy) and [help wanted](https://github.com/trailofbits/manticore/labels/help%20wanted) labels.

## FAQ

### How does Manticore compare to angr?

Manticore is simpler. It has a smaller codebase, fewer dependencies and features, and an easier learning curve. If you come from a reverse engineering or exploitation background, you may find Manticore intuitive due to its lack of intermediate representation and overall emphasis on staying close to machine abstractions.

### Was Manticore part of the Trail of Bits CRS?

Not exactly. The [Trail of Bits CRS](https://blog.trailofbits.com/2015/07/15/how-we-fared-in-the-cyber-grand-challenge/) used [FrankenPSE](https://blog.trailofbits.com/2016/08/02/engineering-solutions-to-hard-program-analysis-problems/) to provide its binary symbolic execution capabilities. FrankenPSE and Manticore share the same heritage: [PySymEmu](https://github.com/feliam/pysymemu) (2013). The difference between the two stems from their respective use-cases.

Manticore is designed so an expert user can guide it, and therefore supports flexible APIs that help its users achieve specific goals. Manticore also supports more architectures and binary file formats.

FrankenPSE was designed to tightly integrate with the Trail of Bits CRS. This includes sharing the same program snapshot representation as the [GRR fuzzer](https://github.com/trailofbits/grr). FrankenPSE is also x86-only and uses [microx](https://github.com/trailofbits/microx), a lightweight, single-instruction x86 instruction JIT executor.

## Troubleshooting

### On manticore version 0.2.2 EVM contracts terminate with INVALID/OOG with not apparent reason

This happens because of a known bug in that specific manticore version. The gas limits are too small by default and then most complex transactions will just end with an OutOfGas exception. Even complex constructors could end like this failing to make the contract account. Fix, just change the gas defaults:
```
import manticore.ethereum
manticore.ethereum.ManticoreEVM.create_contract.__defaults__=(0, None, None, None, 0xffffffffffff)
manticore.ethereum.ManticoreEVM.transaction.__defaults__=(0xffffffffffff,)
```

### "ImportError: ERROR: fail to load the dynamic library."

You ran Manticore and it errored on something like this:

```
  File "/root/.virtualenvs/manticore/local/lib/python2.7/site-packages/manticore/core/cpu/abstractcpu.py", line 1, in <module>
    from capstone import *
  File "/root/.virtualenvs/manticore/local/lib/python2.7/site-packages/capstone/__init__.py", line 230, in <module>
    raise ImportError("ERROR: fail to load the dynamic library.")
ImportError: ERROR: fail to load the dynamic library.
```

This is a [known issue](https://github.com/aquynh/capstone/issues/445) in capstone. Try reinstalling capstone with the --no-binary flag.

### I'm seeing "Invalid memory access" messages when I run Manticore on native binaries. I don't think these are correct. Is this a Manticore bug?

Maybe, but it might also be a bug in our disassembler dependency, [Capstone](https://github.com/aquynh/capstone/). One way to check is to try using the `--process-dependency-links` pip flag when installing Manticore. This will install the development branch of Capstone, which may contain useful bug fixes and potentially resolve the issue.

### Manticore was installed successfully, the API is accessible via py scripts, but the commandline `manticore` is not available

Your `$PATH` can be set up incorrectly. Try running manticore via `python -m manticore`.

It might be that you installed manticore with `sudo` (e.g. instead of in a Python virtual environment) and so you don't have permission to run the manticore script.

If you are running our docker image, it might be that you overwritten `/home/manticore` path (e.g. by `-v some_dir_on_host:/home/manticore`) which contains the manticore script in `~/.local` directory.

A deeper fix involves adding the correct directory to your `PATH` environment variable. On Linux you can find manticore script by using `locate`:
```
apt install locate
updatedb  # may require sudo, updates locate cache
locate bin/manticore
```

The last command will find all paths that contains `bin/manticore` and one of them should be your script. This way you can investigate whether:
* you lack permissions
* the script is there or is missing from the system
* you are not in a proper Python virtual environment

## Citation

If you would like to cite Manticore, you can use this bibtex.

```
@misc{trailofbits-manticore,
  title  = "Manticore: Symbolic Execution for Humans",
  author = "Trail of Bits",
  howpublished = {\url{https://github.com/trailofbits/manticore}}
}
```

