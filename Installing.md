Linux
====
* Install pyswisseph and PyQt
* <specific stuff for this>


Windows
====
Pyswisseph:
* Install mingw
* download pyswisseph
* edit the setup.py file to include the following for building the module: 
```python
extra_link_args = ['-lpthread']
```
* build the module and install it
* Now that the module is installed, get swisseph_18 and place it in c:\swisseph, since this is where it keeps the swisseph ephmeris files