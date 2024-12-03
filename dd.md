Requirements

# um-modify requitements

## General requirements​
**Main functionality:** replace the data of a UM file​
**Language:** Python (>=3.10)​
**Audience:** Researchers / ACCESS model users​
**Interface type:** API and CLI​


## Specific requirements​
**Supported UM input files:** UM files (Ancillary files, Restart Dump files, Fields files​)
**Supported replacement sources:** NetCDF data, UM file data, ufunc (https://numpy.org/doc/2.1/reference/ufuncs.html) applied element-wise to input data​

​

API requirements​

Main function: modify()​

Return: Output path​

Side effects: Writes the modified UM file (output path) on disk​

Main function arguments:​

 input_file: path to the UM input file to modify​

 replacement_source: path to the netCDF file, UM file or ufunc for the replacement​

 stash_codes: List of STASH codes to include in the data replacement (only STASH codes listed will have data replaced)​

 output_path: Path to the modified UM output file​

 nan_vals: List of values in the replacement_source to consider as NaN (data having these values will be replaced as NaN)​

 logging_mode: Mode for the logging messages (debug, default (only warnings), silent (no warnings), verbose)​

 latitude_name: If replacement_source is NetCDF, name of the latitude coordinate​

 longitude_name: If replacement_source is NetCDF, name of the longitude coordinate​

 level_name: If replacement_source is NetCDF, name of the level coordinate​

 time_name: If replacement_source is NetCDF, name of the time coordinate​

​

​
