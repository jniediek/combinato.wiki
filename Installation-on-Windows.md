# Combinato Installation Instructions for Windows 

## 1. General Remark

Combinato works well on Windows, but it is primarily developed for Linux. Combinato is organized as a set of command line tools, which is optimal for remote servers and shell scripting, but might be cumbersome on Windows computers.

So please consider using Combinato on Linux (or OS X). If you decide to use Windows, here are the instructions.

## 1. Installing Python

Any Python distribution should work. We use Combinato with Anaconda for Windows by Continuum. For now, please use the Python 2.7 version. 

You can download Anaconda from [https://www.continuum.io/downloads](https://www.continuum.io/downloads).

Anaconda contains all packages that Combinato depends on (`scipy`, `matplotlib`, `pytables`, `pywt`, `pyqt`).

If you are completely new to Python, you can now run the Anaconda "Test Drive" at [http://conda.pydata.org/docs/test-drive.html](http://conda.pydata.org/docs/test-drive.html).


## 2. Getting the Combinato code

If you use git, clone the repository:

`git clone https://github.com/jniediek/combinato.git`

If you do not use git, download Combinato from [https://github.com/jniediek/combinato/archive/master.zip](https://github.com/jniediek/combinato/archive/master.zip).

Save the repository to a convenient place, for example

`C:\Users\YourUsername\Anaconda\Lib\site-packages`.


## 3. Setting Paths

Combinato uses an executable file as backend for clustering. To automatically select the correct file for your operating system, navigate your shell to the Combinato repository and run

`python setup_options.py`.

Combinato is organized as a collection of executable scripts. These are the files named `css-*` in the repository's main folder. To be able to execute these scripts, add the repository's folder to your `$PATH` as shown below.

For some of the tools in the subdirectories `signalviewer` and `tools`, it is necessary to add the repository's folder to `$PYTHONPATH` as well.

For example, my Combinato repository is in

`/home/johannes/combinato`

and my shell's configuration (`/home/johannes/.bashrc`) contains

    PATH=$PATH:/home/johannes/combinato
    PYTHONPATH=$PYTHONPATH:/home/johannes/combinato
    export PATH PYTHONPATH

# 4. Testing the Installation

1. Open a new shell
2. Navigate to the Combinato repository
3. Enter `python tools/test_installation.py`

In case everything worked, you will see the following output:

    Found Combinato
    Found SPC binary
    Your version of pytables is 3.2.2
    Combinato clustering setup: no problems detected.
    Found display
    Found 'montage', plotting continuous data possible.

# 5. Support
In case of any errors, feel free to contact me (Johannes) at `jonied@posteo.de`.
