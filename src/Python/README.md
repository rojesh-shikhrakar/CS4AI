# Python

Python remains the dominant language, the "lingua franca" of the AI ecosystem due to its simplicity and massive, unstoppable ecosystem of libraries, frameworks, and community support. Pure Python is incredibly slow, hence most of the libraries (numpy, pytorch, tensorflow, pandas, polars etc) are written in C/C++/Rust under the hood. You get the speed of C with the readability of Python.


## Setup

The first hard stuff before writing your algorithm is getting your local environment setup without breaking your computer's native system files.

You can install python from [python.org](https://www.python.org/) but we'll use a different route.

### [UV](https://docs.astral.sh/uv/)

Written in Rust by the team at Astral, uv is an incredibly fast, single-binary tool designed to replace pip, pip-tools, virtualenv, and pyenv all at once. It can install packages up to 10–100x faster than standard tools, making it the new favorite of the AI engineering world.


```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

If you want to manage system-level dependencies (e.g., CUDA for GPU acceleration, MKL for optimized linear algebra, BLAS/LAPACK numerical libraries, HDF5 for large dataset storage, R language runtime, and graphics libraries like Qt or GTK), UV might sometimes give you compilation error. In such cases, it might be useful to install conda and use UV on top of it.

```
conda create -n myenv python=3.11
conda activate myenv
pip install uv
```

Conda and UV package versions may conflict. In such case re-install specific version of package with uv.

But in most cases installing uv itself is enough.

### Working with UV

List and install available python version

`uv python install 3.12`: Install specific Python version, skip the version to install the latest stable release

Initialize a project

- `uv init example`: Initialize project example (optional) in current dir with pyproject.toml specification.
- `uvx cookiecutter https://github.com/osprey-oss/cookiecutter-uv.git` install/run cookiecutter with a specific [cookiecutter template](https://github.com/osprey-oss/cookiecutter-uv)

The `uvx` command invokes a tool without installing it, equivalent to `uv tool run`.

Navigate to your project folder and execute:

```uv venv .venv --python 3.12```
Creates an isolated workspace (a virtual environment) named '.venv' using Python 3.12

You need to activate the environment:
- macOS / Linux: `source .venv/bin/activate`
- Windows (PowerShell): `.venv\Scripts\activate`

Your terminal prompt will now show (.venv), signaling that you are safely inside your isolated sandbox.

Install AI Packages

```uv pip install numpy pandas matplotlib scikit-learn torch torchvision```

This creates a highly reproducible pyproject.toml file automatically lock-syncing your dependencies, ensuring your AI code runs flawlessly on any machine you share it with.

```uv run main.py`` to run the main.py script.


```uv lock```
```uv sync```

## Further Reference

- [Official Python Tutorial](https://docs.python.org/3/tutorial/index.html)