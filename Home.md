The SCNI Toolbar is a library of Matlab functions and graphical user interfaces (GUIs) that provide researchers with a simple and intuitive method of loading, editing, and saving parameters for a variety of systems involved in visual neurophysiology and neuroimaging experiments. While it has been specifically tailored to meet the needs of the Section on Cognitive Neurophysiology and Imaging (SCNI) and the Neurophysiology Imaging Facility (NIF) at the National Institutes of Health, it may be of more general use.

The main principle of the SCNI Toolbar is modularity. A structure named 'Params' is used to organize and easily pass many parameters between functions. Some of the toolbar's buttons launch GUIs, each of which is written specifically to edit the parameters related to a specific aspect of experimental control, such as hardware devices. 

### Visual stimulus presentation:
* [PsychToolbox 3](http://psychtoolbox.org/)
* [DataPixx2](http://vpixx.com/products/tools-for-vision-sciences/display-drivers/datapixx2/)
* [PLDAPS 4.2](https://github.com/HukLab/PLDAPS)
* [Blender game engine](https://www.blender.org/) (...Coming soon)
* [Unity game engine](https://unity3d.com/) (...Coming soon)

### Neurophysiology recording:
* [Tucker Davis Technologies (OpenEx and Synapse)](http://www.tdt.com/Synapse/index.html)
* [Open Ephys](http://www.open-ephys.org/gui/)

### Behavioural control:
* [SR Research EyeLink](http://www.sr-research.com/)
* [Pupil Labs](https://pupil-labs.com/pupil/)
* [OptiTrack Motive](http://optitrack.com/products/motive/) (...Coming soon)

![SCNI Toolbar](https://user-images.githubusercontent.com/7523776/29939330-7a9c36d2-8e59-11e7-9f72-19291bdcd324.png)

## Requirements
The SCNI toolbar GUIs are optimized for Matlab R2014b and later running on Ubuntu, which is the recommended system for running timing-critical visual neuroscience experiments under PsychToolbox. The functions should work correctly on Windows and OS X, but some formatting of the GUIs may be off and performance has not been tested.

## About
The SCNI Toolbar was developed by Dr Aidan Murphy in the [Section on Cognitive Neurophysiology and Imaging](https://www.nimh.nih.gov/labs-at-nimh/research-areas/clinics-and-labs/ln/scni/index.shtml), headed by Dr David Leopold at the National Institutes of Mental Health. 
