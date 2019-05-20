### 1.0. Installation: 

* Download and install [Anaconda](http://continuum.io/downloads) from Continuum Analytics. This is an open source package and environment manager that will make installing various Python libraries much easier. When Anaconda is installed, open a terminal window and run an update by typing:
```
conda update conda
```
* Install [IPython](http://ipython.org/install.html) using conda. IPython provides extensions to the Python programming language that make working interactively convenient and efficient. 
```
conda update ipython
```

* Install/ update some other libraries that we will use:

```python
conda update numpy		# basic numerical functions
conda update scipy		# scientific functions
conda update pandas		# improved numerical
conda update matplotlib 	# Matlab-style plotting
conda update spyder 		# Matlab-esque IDE
conda update seaborn		# Pretty plotting defaults
```

* Install some packages not available through conda, using pip:

```python
pip install mayavi		# 3D graphics
pip install bokeh		# animated graphics
pip install pymatlab 		# Call Matlab from Python
```


### 2.0. Getting started
* Open our current IDE ‘Spyder’ from the terminal window
* In the terminal, type:

``ipython notebook``

Ipython will open a browser tab showing the current directory. Navigate to the example iPython notebook file: ‘.py’ and click it to open.

 
### 3.0. Specialist python packages

### Neurophysiology:
* Neo – reads data formats from TDT, Plexon, NeuroExplorer, Spike2, Axon, BlackRock, etc. 
* [OpenElectrophy](https://github.com/OpenElectrophy/OpenElectrophy) – built on top of Neo and adds GUI and other functionality such as spike sorting
* [NeuroTools](https://github.com/NeuralEnsemble/NeuroTools)
* [SpikeSort](https://github.com/btel/SpikeSort) – spike sorter
* [SpikePy](https://github.com/davidlmorton/spikepy) - 
* [Klusta](https://klusta.readthedocs.io/en/latest/) – spike sorting tools from Carandini & Harris labs at UCL	
* [Spyke](https://github.com/spyke/spyke) - spike sorting tools from Swindale lab at UBC.

### Neuroimaging:
* [PiBabel](https://nipy.org/nibabel/) – read/ write neuroimaging data of every format (except Paravision, obviously).
* [NiPy](https://nipy.org/) - 

### Open-source software that can be scripted in Python:
* [Blender](https://www.blender.org/) - 3D modeling, animation and video editing
* [Slicer 3D](https://www.slicer.org/) - neuroimaging processing
* [FreeCAD](https://www.freecadweb.org/) - computer aided design 

