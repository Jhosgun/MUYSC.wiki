# Muography Simulation Code (MUTE)

This repository contains a Python simulation of Muography - a geophysics technique that provides insight into the structures and densities of geological bodies. 

## Overview

The program in this repository is designed to create a 3D model of the chosen geological structure and then simulate muon absorption and deflection through the structure. This is done by creating "muon paths" through the structure and measuring the expected absorption for each path. These measurements can be visualized as lines on the 3D model, with each line representing the path of a simulated muon.

## How it works

The code has been developed in Python and uses the `numpy`, `matplotlib`, `requests`, `scipy`, and `os` libraries. The `srtm.py` library is used to retrieve elevation data from NASA's Shuttle Radar Topography Mission (SRTM).

## Classes and Functions

The code includes a single class, `Mute`, with several methods:

* `__init__`: Initialize a `Mute` object with geographical coordinates, data source, colormap, and resolution.
* `measure`: Calculate the Haversine distance between two geographical points.
* `elevation`: Calculate the elevation data for the region defined in the `Mute` object.
* `pointView`: Set the observation and reference points, which are used to determine the paths that muons will take through the model.
* `plot_lines`: Plot the 3D model with muon paths represented as lines.
* `calculate_distance`: Calculate the total path length of each simulated muon, including the length of path within the geological structure.
* `plot_structure`: Plot the 3D model without any muon paths.
* `plot_points`: Plot the 3D model with observation and reference points.
* `section`: Plot the cross-sectional view of the structure.
* `save`: Save the 3D model and muon paths as a PDF.

## How to use it

You can create a `Mute` object as follows:

```python
region = [1.23, 1.25, -75.52, -75.55, 'Name of Structure']
points = 500
cmap = cm.terrain
mute = Mute(region, points, srtm1_data, cmap)
