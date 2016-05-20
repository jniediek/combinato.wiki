# Combinato Installation Instructions for Windows 

## 1. General Remark

Combinato works well on Windows, but it is primarily developed for Linux. Combinato is organized as a set of command line tools, which is optimal for remote servers and shell scripting, but might be cumbersome on Windows computers.

So please consider using Combinato on Linux (or OS X). If you decide to use Windows, here are the instructions.

## 2. Installing Python

Any Python distribution should work. We use Combinato with Anaconda for Windows by Continuum. For now, please use the Python 2.7 version. 

You can download Anaconda from [https://www.continuum.io/downloads](https://www.continuum.io/downloads).

Anaconda contains all packages that Combinato depends on (`scipy`, `matplotlib`, `pytables`, `pywt`, `pyqt`).

If you are completely new to Python, you can now run the Anaconda "Test Drive" at [http://conda.pydata.org/docs/test-drive.html](http://conda.pydata.org/docs/test-drive.html).


## 3. Getting the Combinato code

If you use git, clone the repository:

`git clone https://github.com/jniediek/combinato.git`

If you do not use git, download Combinato from [https://github.com/jniediek/combinato/archive/master.zip](https://github.com/jniediek/combinato/archive/master.zip).

Save the repository to a convenient place, for example

`C:\Users\YourUsername\Anaconda\Lib\site-packages`.


## 4. Setting Paths

Combinato uses an executable file as backend for clustering. To automatically select the correct file for your operating system, navigate your shell to the Combinato repository and run

`python setup_options.py`.


## 5. Testing the Installation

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

## 6. Using the Combinato Scripts

In Windows, you cannot simply run the scripts named `css-*`, but you have to prepend `python` to each command. For example, to run `css-simple-clustering`, enter

`python css-simple-clustering`,

or, if the current directory of your command prompt is different from the Combinato repository (this will almost always be the case!),

`python C:\Path\To\Combinato\css-simple-clustering`.

This is cumbersome, and this problem does not exist with Linux and OS X. See the [[FAQ|FAQ]] to learn why Combinato is made this way.

## 7. Support
In case of any errors, feel free to contact me (Johannes) at `jonied@posteo.de`.
