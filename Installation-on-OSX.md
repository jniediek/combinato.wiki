# Combinato Installation Instructions for OS X 

## 1. Installing Python

Any Python distribution should work. We use Combinato with Anaconda for OS X by Continuum. For now, please use the Python 2.7 version. 

You can download Anaconda from [https://www.continuum.io/downloads](https://www.continuum.io/downloads).

Anaconda contains all packages that Combinato depends on (`scipy`, `matplotlib`, `pytables`, `pywt`, `pyqt`).

If you are completely new to Python, you can now run the Anaconda "Test Drive" at [http://conda.pydata.org/docs/test-drive.html](http://conda.pydata.org/docs/test-drive.html).


## 2. Getting the Combinato code

If you use git, clone the repository:

`git clone https://github.com/jniediek/combinato.git`

If you do not use git, download Combinato from [https://github.com/jniediek/combinato/archive/master.zip](https://github.com/jniediek/combinato/archive/master.zip).

Save the repository to a convenient place, for example

`/Applications/anaconda/lib/python2.7/site-packages`.


## 3. Setting Paths

Combinato uses an executable file as backend for clustering. To automatically select the correct file for your operating system, navigate your shell to the Combinato repository and run

`python setup_options.py`.

Combinato is organized as a collection of executable scripts. These are the files named `css-*` in the repository's main folder. To be able to execute these scripts, add the repository's folder to your `$PATH`: The path is set in the file `.bash_profile` in your user directory. For example, this file should contain a line like

`export PATH=$PATH:/Applications/anaconda/lib/python2.7/site-packages/combinato`.

For some of the tools in the subdirectories `signalviewer` and `tools`, it is necessary to add the repository's folder to `$PYTHONPATH` as well.


## 4. Testing the Installation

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

If you see `Plotting continuous data will not work`, don't worry. This feature requires ImageMagick, but it is not crucial.

## 5. Running the Tutorial

You are now ready to do the Combinato tutorial.
- [[Part I|Tutorial-Synthetic-Data]]
- [[Part II|Tutorial-Synthetic-Data-II]] 
- [[Part III|Tutorial-Real-Data]] 

## 6. Support
In case of any errors, feel free to contact me (Johannes) at `jonied@posteo.de`.
