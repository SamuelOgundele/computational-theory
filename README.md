# SHA-256 Assessment Notebook

This repository contains a Jupyter notebook that builds a complete implementation of the **SHA-256** hashing algorithm step by step in Python, following the official standard: [FIPS PUB 180-4, the Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf). The finished `sha256(msg)` function is tested against NIST's published examples and against Python's built-in `hashlib`, and gives the same digest for every test message.

SHA-256 takes any message and produces a fixed 256-bit "fingerprint" (a hash) of it. It is used everywhere, from checking downloaded files to passwords and Bitcoin. Instead of using Python's built-in version, this notebook works through how the algorithm is put together, explaining each piece in plain language next to the code that implements it.

---

## What the notebook covers

| Problem | Topic | What it does |
|---|---|---|
| **1** | Representing SHA-256 data | Shows how 32-bit words, lists of words, messages, 512-bit blocks, the 256-bit hash and big-endian numbers can be stored in Python, with a small example for each. |
| **2** | SHA-256 bitwise operations | Implements the six bit-mixing functions SHA-256 uses: `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1`. Each one works on 32-bit numbers using NumPy. |
| **3** | Generating the SHA-256 constants | Recreates the 64 "round constants" from the cube roots of the first 64 prime numbers, and checks that every one matches the official standard. |
| **4** | Padding and parsing messages | Writes a generator, `block_parse(msg)`, that pads a message as the standard requires (a `1` bit, zero bits, then the 64-bit length) and splits it into 512-bit blocks of sixteen 32-bit words. It is tested on NIST's examples and on the boundary lengths where a message needs one or two final blocks. |
| **5** | The SHA-256 compression function | Builds the initial hash value from the square roots of the first 8 primes, the 64-word message schedule, a single round, and the full compression function. Each part explains one step, such as how `Ch`, `Maj` and the `Σ` functions are used, and the results for `"abc"` match NIST's worked example. |
| **6** | Complete SHA-256 | Combines everything into `sha256(msg)`, which returns the 64-character hex digest of a message. It is tested against Python's `hashlib.sha256` on the empty message, ASCII and non-ASCII text, lengths close to the padding boundaries, and a long message. |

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
git clone <https://github.com/SamuelOgundele/computational-theory.git>
cd <REPOSITORY_FOLDER_NAME>
```

Replace `<REPOSITORY_FOLDER_NAME>` with the folder that gets created.

If you don't want to use Git, you can also click **Code → Download ZIP** on the GitHub page and unzip it.

### 2. Create a Python environment

An "environment" is a separate space with its own Python and packages, so this project doesn't interfere with anything else on your computer. Create one called `assessment` with Python 3.14.8, then switch to it:

```bash
conda create -n assessment python=3.14.8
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

**Note:** The notebook only needs NumPy for its 32-bit numbers, plus `ipykernel` and `jupyterlab` to run it. It also uses `hashlib` to check its results, but `hashlib` is part of Python's standard library, so there's nothing to install for it.

```bash
pip install numpy ipykernel jupyterlab 
```

### 4. Open the project in VS Code

1. Open VS Code and go to **File → Open Folder…**, then pick the folder you cloned.
2. Open `problems.ipynb` from the file list on the left.
3. Click **Select Kernel** in the top-right corner of the notebook, then choose **Python Environments → assessment**. This tells VS Code to run the code with the environment you just set up.

---

## Running and navigating the notebook

**Run everything from the top.** Click **Run All** at the top of the notebook. The cells must run in order, because later cells use functions and values made in earlier ones. For example, Problem 3 uses the NumPy import from Problem 2, and Problem 6 uses functions from Problems 2 to 5. If you open the notebook and run a cell in the middle on its own, you may see a `NameError`. Running all the cells from the top fixes this.

**Problem 1 asks you to type something.** The **Input messages** example in Problem 1 uses `input()` to ask for a message. When it runs, a text box appears at the top of VS Code. Type any message and press Enter, and the notebook will continue.

**How it's laid out:**

- The notebook is split into **Problems 1–6**, each starting with a heading and the task it answers.
- Inside each problem, a **Markdown cell** explains the idea in plain language, and the **code cell** below it does the work. The **output** under the code shows the result.
- **Problem 2** has one section per function: what it does, the code, and an example result printed in binary.
- **Problems 3 to 6** are split into **Parts**, matching the steps in each task. Each code cell starts with the lines that create the values it uses, or a comment saying which earlier part they come from, so you can see where every number comes from.
- The problems build on each other: Problem 5 uses the functions from Problems 2 and 3 and `block_parse` from Problem 4, and Problem 6 uses all of them. This is another reason to run the notebook from the top.
- In VS Code, the **Outline** view (in the Explorer sidebar) lists all the headings, so you can jump straight to any problem.

---
## Checking the results

The notebook doesn't just print results; it checks them against independent sources:

- **The Secure Hash Standard:** the 64 round constants (Problem 3) and the initial hash value (Problem 5) are compared with the values printed in FIPS 180-4.
- **NIST's worked examples:** the padded blocks for `"abc"` and `"abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq"` (Problem 4) are compared with NIST's SHA-256 example document. The message schedule, the first round and the final hash value for `"abc"` (Problem 5) give the same values as that document.
- **Python's `hashlib`:** the finished `sha256(msg)` function (Problem 6) is compared with `hashlib.sha256` on a range of messages.

The tests print their result next to the expected one and use `assert`, so the notebook stops with an error if anything doesn't match. For example, `sha256(b"abc")` gives:

```
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

which is the digest in NIST's example document.

---

## References

- National Institute of Standards and Technology (2015). *FIPS PUB 180-4: Secure Hash Standard (SHS)*. [https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf)
- National Institute of Standards and Technology. *SHA-256 example with intermediate values*. [https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf)
- NumPy documentation. [https://numpy.org/doc/stable/](https://numpy.org/doc/stable/)
- Python documentation: `hashlib`. [https://docs.python.org/3/library/hashlib.html](https://docs.python.org/3/library/hashlib.html)