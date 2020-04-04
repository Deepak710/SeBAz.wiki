<div align="justify">

This page lists out all the tools required to start with the modification of SeBAz in accordance to *your* taste!

## Python 3.8.2

Python 3.8.2 was used to develop the tool. To install python on your system, 

* Download and install [python](https://www.python.org/downloads/ "") version 3.8.2 or greater. If you are going to develop in **linux**(you need it to test the code anyways), then install directly from your package manager. Again, stressing on using version **3.8.2 or greater**!

## pip Packages

The following packages are used to make the tool great and needs to be installed using `pip`. Use of a virtual environment is highly recommended.

* [ReportLab](https://pypi.org/project/reportlab/ "") to generate the PDF

* [HuePy](https://pypi.org/project/huepy/ "") to print colored text on the terminal

* [Enlighten](https://pypi.org/project/enlighten/ "") to manage the progress bar on the console

* [PyInstaller](https://pypi.org/project/PyInstaller/ "") to bundle the code into a single package

* [fabulous](https://pypi.org/project/fabulous/ "") to display image in the terminal

To install all these packages, run the following commands

> `python3.8 -m venv prodvirenv`

> `source prodvirenv/bin/activate`

> `pip install --upgrade pip`

> **`pip install reportlab huepy enlighten pyinstaller fabulous`**
</div>