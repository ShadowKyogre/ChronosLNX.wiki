Linux
====
* Install pyswisseph, PyQt, and python-dateutil through your distribution's package manager.
* Download the master tarball or clone the git repository
* Run with the following command:
```
/path/to/python3 main.py
```


Windows
====
Python 3:
* follow instructions in installer

Pyswisseph:
* Install mingw
* download [pyswisseph](http://pypi.python.org/pypi/pyswisseph/)
* edit the setup.py file to include the following for building the module: 
```python
extra_link_args = ['-lpthread']
```
* build the module (ideally specifying the compiler to be MinGW) and install it
* Now that the module is installed, get [swisseph_18](http://www.astro.com/ftp/swisseph/ephe/archive_zip/sweph_18.zip) and place the contents in c:\swisseph, since this is where it keeps the swisseph ephmeris files on windows

python-dateutil:
* edit tzwin.py because of [this bug](https://bugs.launchpad.net/dateutil/+bug/1010050)

PyQt:
* follow instructions in installer

Running the program itself:
* Download the master tarball or clone the git repository
* Run with the following command:
```
\path\to\python3 main.py
```