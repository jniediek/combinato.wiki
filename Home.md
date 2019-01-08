# Welcome to the Combinato Wiki

## Introduction
_Combinato Spike Sorting_ is a software for spike extraction, automatic spike sorting, manual improvement of sorting, artifact rejection, and visualization of continuous recordings and spikes. It offers a toolchain that transforms raw data into single/multi-unit spike trains. The software is largely modular, thus useful also if you are interested in just extraction or just sorting of spikes.

Combinato Spike Sorting works very well with large raw data files (tested with 100-channel, 15-hour recordings, i.e. > 300 GB of raw data). Most parts make use of multiprocessing and scale well with tens of CPUs.

Combinato is a collection of a few command-line tools and two GUIs, written in Python and depending on a few standard modules. It is being developed mostly for Linux, but it works on Windows and OS X, too.

## News
There is a preliminary version support Python3 and Qt5 now, see [Python3 Qt5](Python3-Qt5)

## Installation
- [[Installation on Linux|Installation-on-Linux]] (recommended)
- [[Installation on Windows|Installation-on-Windows]]
- [[Installation on OS X|Installation-on-OSX]]

## Tutorial 
- [[Part I|Tutorial-Synthetic-Data]]
- [[Part II|Tutorial-Synthetic-Data-II]]
- [[Part III|Tutorial-Real-Data]]

## More information 
- [[FAQ|FAQ]]
- [[Detailed information|Details]]
- [[Using the GUI|Gui-Keys]]
- [[Continuous signal viewer|Signalviewer]]
- [[Post Sorting Artifact Options|Post-Sorting-Artifacts]]

#### Back to the Code
[Combinato Repository](..)
