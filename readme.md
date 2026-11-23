------------------------------------------------------------------------

# Introduction to Machine Learning course 2026-2027

## Applied Bioinformatics Division, DKFZ.

Welcome to the course exercises. Here you will find relevant information as of how to set-up the python libraries needed for the exercises, as well as an introductory script to familiarize yourself with some basic python code we will use throughout the course.

## Getting started

Requirements

- Python 3.10 or newer (tested with Python 3.13)
- 8 GB of RAM (recommended)

Check your Python version:

``` bash
python3 --version   # macOS / Linux
python --version    # Windows
```

**Mac users:** check that your Python matches your computer's chip:

``` bash
python3 -c "import platform; print(platform.machine())"
```

On a Mac with an Apple chip (M1, M2, ...) this must print `arm64`. If it prints `x86_64`, your Python is an Intel version and PyTorch
(needed for the neural network exercises) will not work. In that case:

1. Download and install Python 3.13 from [python.org](https://www.python.org/downloads/macos/) (choose the *macOS 64-bit universal2 installer*).
2. In step 2 below, create the environment with this command instead of `python3 -m venv scrna_env`:

``` bash
/Library/Frameworks/Python.framework/Versions/3.13/bin/python3 -m venv scrna_env
```

(The full path makes sure the new Python is used, and not the Intel one that `python3` points to. If you installed another
version, replace `3.13` with it; `ls /Library/Frameworks/Python.framework/Versions/` shows which versions are installed.)

## IDE: Visual Studio Code

We recommend [Visual Studio Code](https://code.visualstudio.com/) as the IDE for this course. After installing it, open the **Extensions** panel (`Ctrl+Shift+X` / `Cmd+Shift+X`) and install the **Python** and **Jupyter** extensions from Microsoft. With these you can open and run the `.ipynb` notebooks directly in VS Code, and use its built-in terminal (**Terminal \> New Terminal**) to run the installation commands below.

## Installation (Python virtual environment)

**1. Go to the course folder**

``` bash
cd path/to/the/course/folder
```

**2. Create the virtual environment** (a folder called `scrna_env`)

``` bash
# macOS / Linux   (Mac with an Intel Python: use the command from "Mac users" above)
python3 -m venv scrna_env

# Windows
python -m venv scrna_env
```

**3. Activate it** (do this every time you open a new terminal)

``` bash
# macOS / Linux
source scrna_env/bin/activate

# Windows (Command Prompt)
scrna_env\Scripts\activate

# Windows (PowerShell)
scrna_env\Scripts\Activate.ps1
```

Your prompt should now start with `(scrna_env)`.

**4. Install all packages**

``` bash
python -m pip install --upgrade pip
pip install numpy pandas scipy matplotlib seaborn scanpy anndata h5py umap-learn pynndescent numba scikit-learn torch jupyterlab ipykernel
```

**5. Register the environment as a Jupyter kernel**

``` bash
python -m ipykernel install --user --name scrna_env --display-name "Python (scrna_env)"
```

**6. Check that everything works**

``` bash
python -c "import scanpy, seaborn, umap, sklearn, torch; print('scanpy', scanpy.__version__, '| torch', torch.__version__)"
```

If it prints the scanpy version without errors, you are ready.

**7. Open the notebook**

- **In VS Code:** open the course folder (**File \> Open Folder**), open the notebook, click **Select Kernel** (top right) and choose `scrna_env` / `Python (scrna_env)`.
  If VS Code was already open while you created the environment, it will not show up in the list yet: press `Cmd+Shift+P`
  (Mac) / `Ctrl+Shift+P` (Windows/Linux), run **Developer: Reload Window**, and select the kernel again.
- **In the browser:** run `jupyter lab` and select the kernel `Python (scrna_env)` (**Kernel \> Change Kernel**).

When you are done, you can deactivate the environment with `deactivate`.

### Troubleshooting

- **`Failed to build wheels for numba / llvmlite`**: your Python version is probably too new for the available numba packages. Install pre-built packages only with `pip install --only-binary=:all: numba llvmlite`, or create the environment with an older Python (e.g. 3.12).
- **The environment / kernel does not appear in VS Code's kernel list**: press `Cmd+Shift+P` (Mac) / `Ctrl+Shift+P` (Windows/Linux),
  run **Developer: Reload Window**, and open the kernel list again.
- **`ModuleNotFoundError: No module named 'scanpy'` in the notebook**: the notebook is not using the environment's kernel. Repeat step 5 and select `Python (scrna_env)` as the kernel.
- **The kernel crashes ("kernel died")**: close other programs to free memory and restart the kernel.
- **Already created the environment for earlier exercises?** Activate it and run `pip install torch`.
- **`No matching distribution found for torch`, or *"A module that was compiled using NumPy 1.x cannot be run in NumPy 2"* when
  importing torch** (Mac): your Python is an Intel (`x86_64`) version (see *Mac users* above). Install Python from
  [python.org](https://www.python.org/downloads/macos/), delete the old environment folder and create it again (steps 2–5).

# Machine Learning course – single-cell RNA-seq exercises

Exercises based on a single-cell RNA-seq dataset of human breast tissue from the [Tabula Sapiens](https://tabula-sapiens-portal.ds.czbiohub.org/) consortium.

## Files

| File | Description |
|------------------------------------|------------------------------------|
| `01_scRNAseq_breast_exploration_QC.ipynb` | Introductory notebook: data exploration, quality control, PCA/UMAP and marker genes |
| `tabula_sapiens_breast_counts.h5ad` | Dataset (raw counts, \~15,000 cells from 2 donors) |

Keep both files in the same folder.

Start with the notebook **`01_scRNAseq_breast_exploration_QC.ipynb`**, which serves as the introduction to the course. Go through it cell by cell: it shows how single-cell data are stored, how to explore and quality-check them, and how to normalise and visualise them with PCA and UMAP. Read the explanations and try to run each cell. The processed dataset that the script saves at the end (`tabula_sapiens_breast_processed.h5ad`) will be used in the following exercises.
