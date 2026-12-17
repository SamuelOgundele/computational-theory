# SHA-256 Assessment Notebook

This repository contains a Jupyter notebook that builds up the parts of the **SHA-256** hashing algorithm step by step in Python, following the official standard: [FIPS PUB 180-4, the Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf).

SHA-256 takes any message and produces a fixed 256-bit "fingerprint" (a hash) of it. It is used everywhere, from checking downloaded files to passwords and Bitcoin. Instead of using Python's built-in version, this notebook works through how the algorithm is put together, explaining each piece in plain language next to the code that implements it.

---

## What the notebook covers

| Problem | Topic | What it does |
|---|---|---|
| **1** | Representing SHA-256 data | Shows how 32-bit words, lists of words, messages, 512-bit blocks, the 256-bit hash and big-endian numbers can be stored in Python, with a small example for each. |
| **2** | SHA-256 bitwise operations | Implements the six bit-mixing functions SHA-256 uses: `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1`. Each one is stored as a 32-bit number using NumPy. |
| **3** | Generating the SHA-256 constants | Recreates the 64 "round constants" from the cube roots of the first 64 prime numbers, and checks that every one matches the official standard. |

Each problem has short written explanations (Markdown cells) followed by the code (code cells) and the output it produces.

---

## What's in this repository

```
.
├── README.md          <- this file
├── problems.ipynb     <- the notebook with all the work
└── requirements.txt   <- list of Python packages to install
└── agents.md          <- Explains the use of AI
```

The notebook doesn't need any data files, images or downloads. Everything it uses is created by the code itself.

---

## What you need

These are the tools I used. Other setups will probably work too, but this is the tested one.

| Tool | What it's for | Download |
|---|---|---|
| **Miniconda** | Installs Python and keeps this project's packages separate from everything else on your computer | [Install Miniconda](https://www.anaconda.com/docs/getting-started/miniconda/install) |
| **Python 3.14** | The programming language (tested on **3.14.8**) | Installed by Miniconda in the steps below |
| **Git** | Downloads (clones) this repository | [Download Git](https://git-scm.com/downloads) |
| **VS Code** | The editor used to open and run the notebook | [Download VS Code](https://code.visualstudio.com/) |
| **GitHub** | Where this repository is stored | [Github.com](https://github.com/) |

In VS Code, also install the **Python** and **Jupyter** extensions from the Extensions tab (the square icon on the left sidebar). They let VS Code open and run `.ipynb` notebooks.

---

## Setup

### 1. Clone the repository

"Cloning" means downloading a copy of the repository to your computer. Open a terminal (on Windows, use the **Anaconda Prompt** that comes with Miniconda) and run:

```bash
git clone <REPOSITORY_LINK>
cd <REPOSITORY_FOLDER_NAME>
```

Replace `<REPOSITORY_LINK_HERE>` with the link from the green **Code** button on the GitHub page, and `<REPOSITORY_FOLDER_NAME>` with the folder that gets created.

If you don't want to use Git, you can also click **Code → Download ZIP** on the GitHub page and unzip it.

### 2. Create a Python environment

An "environment" is a separate space with its own Python and packages, so this project doesn't interfere with anything else on your computer. Create one called `sha256` with Python 3.14, then switch to it:

```bash
conda create -n assessment python=3.14
conda activate assessment
```

You can check the Python version with:

```bash
python --version
```

### 3. Install the packages from `requirements.txt`

`requirements.txt` is included in the repository. It lists the Python packages the project needs, along with the exact versions I used. With the environment active, install them all in one go:

```bash
pip install -r requirements.txt
```

**Note:** `requirements.txt` also lists some packages that this notebook doesn't use, such as pandas and scikit-learn. They install without any problems and don't affect anything. If you'd prefer a smaller install, these are the only packages the notebook actually needs:

```bash
pip install numpy ipykernel jupyterlab pandas
```

### 4. Open the project in VS Code

1. Open VS Code and go to **File → Open Folder…**, then pick the folder you cloned.
2. Open `problems.ipynb` from the file list on the left.
3. Click **Select Kernel** in the top-right corner of the notebook, then choose **Python Environments → assessment**. This tells VS Code to run the code with the environment you just set up.

---

## Running and navigating the notebook

**Run everything from the top.** Click **Run All** at the top of the notebook. The cells must run in order, because later cells use functions and values made in earlier ones. For example, Problem 3 uses the `primes` function and the NumPy import from earlier cells. If you open the notebook and run a cell in the middle on its own, you may see a `NameError`. Running all the cells from the top fixes this.

**Problem 1 asks you to type something.** One cell in Problem 1 uses `input()` to ask for a message. When it runs, a text box appears at the top of VS Code (or below the cell in Jupyter Lab). Type any message and press Enter, and the notebook will continue.

**How it's laid out:**

- The notebook is split into **Problems 1–3**, each starting with a heading and the task it answers.
- Inside each problem, a **Markdown cell** explains the idea in plain language, and the **code cell** below it does the work. The **output** under the code shows the result.
- **Problem 2** has one section per function: what it does, the code, and an example result printed in binary.
- **Problem 3** is split into **Parts 1–6**, matching the six steps in the task. Each code cell starts with the lines that create the values it uses, so you can see where every number comes from.
- In VS Code, the **Outline** view (in the Explorer sidebar) lists all the headings, so you can jump straight to any problem.

---

## Reference

- National Institute of Standards and Technology (2015). *FIPS PUB 180-4: Secure Hash Standard (SHS)*. [https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf)