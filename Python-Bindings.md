**Welcome to the bliss wiki for the Python version of Bliss**

## Compilation

1. First compile bliss and install the bliss library as per the README
2. Python 3: For distro's that do not default to python3 install your python3 version of setup_tools

e.g. for Ubuntu 14.04

<code>sudo apt-get install python3-setuptools</code>

Then install the python binding for python3:

<pre>
cd python
sudo python3 setup.py install
</pre>

If your distro defaults to python3 then:

<pre>
cd python
sudo python setup.py install
</pre>

3. Python 2: For distro's that do not default to python2 install your python2 version of setup_tools

Then install the python binding for python2:

<pre>
cd python
sudo python2 setup.py install
</pre>

If your distro defaults to python2 then:

<pre>
cd python
sudo python setup.py install
</pre>

## Using the library

The python bindings are a thin wrapper over the library.  When creating a bl_song(filename) object remember to explicitly free memory before the end-usage e.g.

<pre>
b = bl_song(myfullpath)
b.free()
</pre>

Alternatively use the with syntax:

<pre>
with bl_song(myfullpath) as b:
    pass
</pre>

The python/examples folder contains examples showing how to use the library:

 - https://github.com/Polochon-street/bliss/tree/master/python/examples