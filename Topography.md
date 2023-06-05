# TopographyData Class

This Python class is designed to download topography data from the Shuttle Radar Topography Mission (SRTM) Global 1 arc second (SRTMGL1) database.

## Class Overview

The `TopographyData` class initializes with a list of 4 geographical coordinates that define a region of interest (latitude 1, latitude 2, longitude 1, longitude 2). It can format these coordinates, download the data related to these coordinates, and save the data to a specified path.

### Methods

The class includes the following methods:

* `__init__(self, region_points)`: Initialize a `TopographyData` object with geographical coordinates that define a region of interest.
* `format_coordinate(self, value, positive, negative)`: Formats the input coordinate value with the corresponding prefix (N, S, E, W). Returns a string.
* `download_data(self)`: Checks if the provided region coordinates are correct, and prepares a list of files to be downloaded. Returns a list of filenames.
* `download_file(self, download_url)`: Downloads a file from the provided URL and writes it to the current working directory.
* `download_to_path(self, path)`: Changes the current working directory to the provided path, then downloads and saves all required files in that directory.

## Example Usage

You can use the `TopographyData` class as follows:

```python
# Define region of interest
region_points = [39.7, 40.0, -105.5, -105.0]

# Create TopographyData object
topo_data = TopographyData(region_points)

# Specify path for data download
path = "/path/to/your/directory"

# Download data to specified path
topo_data.download_to_path(path)


This code initializes a TopographyData object for a region near Boulder, Colorado, USA, then downloads the corresponding topographic data files and saves them in the specified path.

