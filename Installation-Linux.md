# Combinato Installation Instructions for Linux

## 1. Getting the code

If you use git, clone the repository:

`git clone https://github.com/jniediek/combinato.git`

If you do not use git, download Combinato at [https://github.com/jniediek/combinato/archive/master.zip](https://github.com/jniediek/combinato/archive/master.zip).

## 2. Installing dependencies

Combinato depends on `scipy`, `pywt`, `matplotlib`, `pytables`, and `pyqt`. Most modern Linux distributions have these packages installed by default. If you miss any of these packages, use your distribution's package manager to install them. 

In Ubuntu and Debian,

`sudo apt-get install python-scipy python-matplotlib python-pywt python-tables python-qt4`

installs all dependencies.


## 3. Setting Paths

Combinato uses an executable file as backend for clustering. To automatically select the correct file for your operating system, navigate to the Combinato repository and run

`python setup_options.py`.

Combinato is organized as a collection of executable scripts. These are the files named `css-*` in the repository's main folder. To be able to execute these scripts, add the repository's folder to your `$PATH`.

For some of the tools in the subdirectories `signalviewer` and `tools`, it is necessary to add the repository's folder to the `$PYTHONPATH` as well.

For example, my Combinato repository is in

`/home/johannes/combinato`

and my shell's configuration contains

    PATH=$PATH:/home/johannes/combinato
    PYTHON
