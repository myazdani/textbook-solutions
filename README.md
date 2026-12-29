# Textbook solutions

Worked solutions, Python implementations, and reproducible numerical results for two textbooks.

## [Elements of Information Theory](information-theory-solutions/)

Thomas M. Cover and Joy A. Thomas, second edition. Browse [solutions by chapter](information-theory-solutions/solutions/README.md) or see the [reproducibility guide](information-theory-solutions/docs/REPRODUCIBILITY.md).

## [Convex Optimization](convex-optimization-solutions/)

Stephen Boyd and Lieven Vandenberghe. Browse [worked examples](convex-optimization-solutions/docs/examples/README.md), [computational exercises](convex-optimization-solutions/docs/computational-exercises/README.md), and [other exercises](convex-optimization-solutions/docs/other-exercises/README.md).

## Running the checks

Use Python 3.11 for information theory and Python 3.12 on Linux for the pinned convex optimization environment. Run each block from the repository root in a fresh shell. Each folder has its own Python project, tests, and generated files.

### Information theory

```sh
cd information-theory-solutions
PYTHONPATH=src python -m unittest discover -s tests
python scripts/validate.py
python scripts/build_index.py --check
```

### Convex optimization

```sh
cd convex-optimization-solutions
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-lock.txt
python -m pip install -e . --no-deps
OPENBLAS_NUM_THREADS=1 python -m pytest
```
