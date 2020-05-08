# <img src="https://github.com/Deepak710/SeBAz/blob/master/Logo.png" alt="SeBAz"/>
<div align="justify">

Welcome to the SeBAz wiki! Here, you can find information related to the functioning of SeBAz
For all those impatient, [this](https://github.com/Deepak710/SeBAz/wiki/SeBAz-silent-run "SeBAz silent run") is how you run SeBAz

## How to use SeBAz
* [Pre-requisites for running SeBAz](https://github.com/Deepak710/SeBAz/wiki/Pre-requisites-for-SeBAz "")
* [Why SeBAz runs *only* as **ROOT**](https://github.com/Deepak710/SeBAz/wiki/Why-SeBAz-runs-only-as-ROOT "")
* [Options available in SeBAz](https://github.com/Deepak710/SeBAz/wiki/Options-available-in-SeBAz "")
* [SeBAz naming convention](https://github.com/Deepak710/SeBAz/wiki/SeBAz-naming-convention "")
* [SeBAz silent run](https://github.com/Deepak710/SeBAz/wiki/SeBAz-silent-run "")
* [SeBAz run with *ALL* the options](https://github.com/Deepak710/SeBAz/wiki/SeBAz-run-with-ALL-the-options "")
* [Use SeBAz to create report from *modified* CSV(s)](https://github.com/Deepak710/SeBAz/wiki/Use-SeBAz-to-create-report-from-modified-CSV(s) "")
* [Going through the log files](https://github.com/Deepak710/SeBAz/wiki/Going-through-the-log-files "")

## How to develop SeBAz
* [Pre-requisites for developing SeBAz](https://github.com/Deepak710/SeBAz/wiki/Pre-requisites-for-developing-SeBAz "")
* [Understanding SeBAz.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-SeBAz.py "")
* [Understanding scripts](https://github.com/Deepak710/SeBAz/wiki/Understanding-scripts "")
* [Understanding argumentParser.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-argumentParser.py "")
* [Understanding benchmarks.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-benchmarks.py "")
* [Understanding optionsParser.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-optionsParser.py "")
* [Understanding reportGenerator.py](https://github.com/Deepak710/SeBAz/wiki/Understanding-reportGenerator.py "")
* [Compiling SeBAz using PyInstaller](https://github.com/Deepak710/SeBAz/wiki/Compiling-SeBAz-using-PyInstaller "")

## Change-log

**[v0.5.1](https://github.com/Deepak710/SeBAz/commit/7ff6e2efde13462f99ee71da66e22204fa8b61e1 "")**

> * Fixed few tests, thanks to Przemek A. for pointing it out
> * Changed the fonts used in the report
> * Added a pie chart in the report showing result of tests

**[v0.5.0](https://github.com/Deepak710/SeBAz/commit/ea4ad7a624575837a2ef53944d3d9b0d35ee4876 "")**

> * Added logo into the tool
> * Changed report color theme to match logo
> * Removed code for CentOS, Fedora, RedHat, and SUSE

**[v0.4.2](https://github.com/Deepak710/SeBAz/commit/e454d382b9ea68607617485c70ba1f6b4b7fc7af "")**

> Completed all tests for CIS Ubuntu 18.04 LTS Benchmarking

**[v0.4.1](https://github.com/Deepak710/SeBAz/commit/e0c2db9a27ccd9e2f711d1b395df229d821b709f "")**

> Completed tests for CIS Ubuntu 18.04 LTS Benchmarking until 5

**[v0.3.3](https://github.com/Deepak710/SeBAz/commit/5e89a26a1852f7902542cc557484db6a69be7521 "")**

> * Completed all tests for CIS Debian 9 Benchmarking
> * Re-organized [scripts](https://github.com/Deepak710/SeBAz/tree/master/linux/scripts "") folder in accordance to distribution specific execution

**[v0.3.2](https://github.com/Deepak710/SeBAz/commit/0c167e7178016167a76d673aa74823b078f42564 "")**

> Completed tests for CIS Debian 9 Benchmarking until 5

**[v0.3.1](https://github.com/Deepak710/SeBAz/commit/d4936cef9dcd4ff699b12763898dd7ee6be6e1be "")**

> * Completed tests for CIS Debian 9 Benchmarking until 4.1
> * Minor bug fixes in Independent tests

**[v0.2.4](https://github.com/Deepak710/SeBAz/commit/f7bbe68cb4de8418ac688c0d40acd33041ca828a "")**

> Completed all tests for CIS Distribution Independent Bench-marking

**[v0.2.3](https://github.com/Deepak710/SeBAz/commit/b590ea225e8c63cb90709986773c9ad4ad20eb65 "")**

> * Completed tests for CIS Distribution Independent Benchmarking until 6.1
> * iptables when called concurrently locks the file. Hence, calling the command with the -w argument
> * Report generation from existing CSV now uses ThreadPoolExecutor to run parallel (In case of multiple report generation)

**[v0.2.2](https://github.com/Deepak710/SeBAz/commit/3dc26545739a0e2932e653e57751a4fbcf12896e "")**

> Tests now run concurrently using MultiThreading concept, with ThreadPoolExecutor

**v0.2.1 (Version control was not maintained)**

> * Finished Independent [5*](https://github.com/Deepak710/SeBAz/commit/d05358c914451434c9a239e387e127e6215aae40 "") tests
> * Log all the commands that are executed in order to perform the tests
> * Removed [termcolor](https://pypi.org/project/termcolor/ "") and [shifted](https://github.com/Deepak710/SeBAz/commit/123ab304c0fd1d4bc6f5aaffe9c638741c19304f "") to using [huepy](https://pypi.org/project/huepy/ "")
> * Removed [progressBar.py](https://gist.github.com/greenstick/b23e475d2bfdc3a82e34eaa1f6781ee4 "Thank you Greenstick") and [shifted](https://github.com/Deepak710/SeBAz/commit/543b7e18af4e4872ee911cefda1d2514cd7f8cd9 "") to using [enlighten](https://pypi.org/project/enlighten/ "")
> * Create report from existing CSV
> * Create report using [ReportLab](https://pypi.org/project/reportlab/ "")
> * Generate CSV that contains results of the tests performed
> * Started with tool that displays which controls passed/failed

**v0.1.0 (Version control was not maintained)**

> * Shifted to master branch from [linux](https://github.com/Deepak710/SeBAz/commits/linux "") branch
> * Single [python script](https://github.com/Deepak710/SeBAz/tree/4e44a29cadb810b1c07460bcd4edc5d8016a4961 "score.py") that just displays the total score and exits
</div>