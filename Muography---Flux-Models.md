# Flux Integrated

This repository includes a Python class, FluxIntegrated, for simulating end-to-end muography.

## Dependencies
Before running the program, make sure the following packages are installed:

pip install os
pip install requests
pip install numpy
pip install matplotlib
pip install scipy

Also, the program uses a module named `TopographyDownloader`. Make sure this module is installed and correctly imported.

## Class Overview: FluxIntegrated

The FluxIntegrated class performs an end-to-end muography simulation.

### Class Initialization

The `FluxIntegrated` class is initialized with a matrix as an input:

```python
flux = FluxIntegrated(matrix)
```

## Class Methods
The `FluxIntegrated` class includes the following methods:

`showData()`: This method prints the azimuth, cenith, and z values from the input matrix.

`int_flux(Lm, theta_in)`: This method calculates and returns the Integrated flux and Open sky flux.

`OpenSky()`: This method visualizes the cenith matrix as an image plot.

`Elevation(Longitude1,Longitude2,Latitude1,Latitude2,Altitude1,Altitude2)`: This method calculates the elevation between two points.

`ShowIntegratedFlux()`: This method visualizes the integrated flux as an image plot.

`ShowDensity()`: This method visualizes the density as an image plot.

ShowOpacity(): This method visualizes the opacity as an image plot.

## Usage
To use the class in your project, you should first import the module:
```python
from FluxIntegrated import FluxIntegrated
```
Then you can create an object and use the methods:

```python
flux = FluxIntegrated(matrix)
flux.showData()
flux.int_flux(Lm, theta_in)
flux.OpenSky()
flux.Elevation(Longitude1,Longitude2,Latitude1,Latitude2,Altitude1,Altitude2)
flux.ShowIntegratedFlux()
flux.ShowDensity()
flux.ShowOpacity()
```