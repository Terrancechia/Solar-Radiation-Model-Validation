# Data requirements

Raw reanalysis files are intentionally not distributed in this repository.

The notebooks require hourly ERA5 fields with consistent coordinates and coverage:

- surface solar radiation downwards (`ssrd`), stored as accumulated energy in J m⁻²;
- total cloud cover (`tcc`), represented as a fraction from 0 to 1;
- validity time;
- latitude and longitude.

For a one-hour accumulation, `ssrd / 3600` gives the mean flux in W m⁻². The notebooks expect contiguous hourly data so the interval cloud proxy can combine the values at the start and end of each radiation interval.

Set `SOLAR_RADIATION_DATA` to the directory containing the downloaded files or edit the configuration cell in each notebook. File discovery and dimension checks are printed before processing.

ERA5 is a reanalysis product and is used here as a gridded benchmark, not as ground truth. Follow the Copernicus Climate Data Store terms and cite the ERA5 dataset and Hersbach et al. (2020) when reproducing the work.
