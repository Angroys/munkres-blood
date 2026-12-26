# munkres-blood: a port of the Python library munkres in Blood

munkres-blood is an independent port of part of the Python library [munkres](https://pypi.org/project/munkres/) 3.0.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: the cheapest way to assign workers to jobs (Hungarian method). Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Munkres.compute`, `pad_matrix`, `make_cost_matrix`, `DISALLOWED` and `UnsolvableMatrix`

**Limits:** Costs must be `int` or `float`. Integers near 2**53, `Decimal` and `Fraction` are refused. None of the many extra solvers of version 3. The original solves matrices with 16 or more cells in C. The port follows both of its methods, so it also picks the same one of several equally good assignments.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/munkres-blood.git
cd munkres-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("munkres")
```

## Tests

4 tests in Blood, and 822 cases with the same result as the original. The port refused 3 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 50 x 50 integers | 1.56 | 0.445 | 3.5 times faster |
| 200 x 200 floats | 33.1 | 3.19 | 10 times faster |
| 3 x 3 integers | 0.0182 | 0.0093 | 2.0 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original munkres already uses compiled code, and that is what the port was compared with.

## Questions

### Can munkres-blood replace the Python library munkres?

Only for the part it covers: `Munkres.compute`, `pad_matrix`, `make_cost_matrix`, `DISALLOWED` and `UnsolvableMatrix`. Costs must be `int` or `float`. Integers near 2**53, `Decimal` and `Fraction` are refused. None of the many extra solvers of version 3. The original solves matrices with 16 or more cells in C. The port follows both of its methods, so it also picks the same one of several equally good assignments. For input it does not cover it stops with an error. You build it yourself, and importing munkres still loads the original.

### Is munkres-blood faster than munkres?

In the main task (50 x 50 integers) this project measured 1.56 ms for the original and 0.445 ms for the Blood version, which is 3.5 times faster. No measured task was slower.

### Does munkres-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
