# Buster

On Buster with python3.7.3: ads1256.cpython-37m-arm-linux-gnueabihf.so

Had some issues with pip3, crashing the ```python3_radiometer_installation.sh```script.  Fixed by re-installing the complete python package:

```
sudo apt purge python python3 python-pip python3-pip

sudo apt autoremove

sudo apt install python python3 python-pip python3-pip
```


Still had an error while running ```sudo python3 RadiometerRun.py```:
```
Traceback (most recent call last):
  File "RadiometerRun.py", line 20, in <module>
    from NightPlot import getNightPlot
  File "/home/pi/src/radiometer/UWOMeteorRadiometer/NightPlot.py", line 10, in <module>
    import matplotlib.pyplot as plt
  File "/usr/lib/python3/dist-packages/matplotlib/pyplot.py", line 2374, in <module>
    switch_backend(rcParams["backend"])
  File "/usr/lib/python3/dist-packages/matplotlib/__init__.py", line 894, in __getitem__
    plt.switch_backend(rcsetup._auto_backend_sentinel)
  File "/usr/lib/python3/dist-packages/matplotlib/pyplot.py", line 196, in switch_backend
    switch_backend(candidate)
  File "/usr/lib/python3/dist-packages/matplotlib/pyplot.py", line 207, in switch_backend
    backend_mod = importlib.import_module(backend_name)
  File "/usr/lib/python3.7/importlib/__init__.py", line 127, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
  File "/usr/lib/python3/dist-packages/matplotlib/backends/backend_gtk3agg.py", line 6, in <module>
    from . import backend_agg, backend_cairo, backend_gtk3
  File "/usr/lib/python3/dist-packages/matplotlib/backends/backend_gtk3.py", line 14, in <module>
    from ._gtk3_compat import GLib, GObject, Gtk, Gdk
  File "/usr/lib/python3/dist-packages/matplotlib/backends/_gtk3_compat.py", line 43, in <module>
    gi.require_version("Gtk", "3.0")
  File "/usr/lib/python3/dist-packages/gi/__init__.py", line 129, in require_version
    raise ValueError('Namespace %s not available' % namespace)
ValueError: Namespace Gtk not available
```
Fixed it with:
```
sudo apt install python3-gi gobject-introspection gir1.2-gtk-3.0
```

# Bullseye

On Bullseye with python3.9.2: ads1256.cpython-39-arm-linux-gnueabihf.so

Error message:
```
Python 3.9.2 (default, Mar 12 2021, 04:06:34) 
[GCC 10.2.1 20210110] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import ads1256
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
SystemError: stop() method: bad call flags
>>> 
```

# Bookworm

A similar error message as with Bullseye