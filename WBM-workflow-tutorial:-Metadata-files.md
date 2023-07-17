WBM workflow tutorial: Metadata files

This tutorial is for the WBM User Community Workshop held at UNH on July 18, 1:30 – 2:30.  Instructions assume the user has an account on the UNH Server "rapid", with a direct installation of WBM.


![image](https://github.com/wsag/WBM/assets/45833300/e3fef2e4-825c-41af-9a87-c7704f743988)

This tutorial shows how to use a new input file when running WBM. Specifically, we will be making a new metadata.init file and building binary data for a new precipitation driver. 

There is precipitation data in /net/nfs/rapid/data/WBM_community_workshop_2023/data/climate/CFSR

To use this precipitation data instead of the MERRA2 data in the test run, we need to do 4 things:

a.	Make a metadata.init file in data_init/climate/ 

b.	Replace the MERRA2 precipitation metadata file with the new CFSR metadata file in test.init

c.	Build the binary input data

d.	Look at the binary input data. Is it the correct spatial extent, spatial resolution, and units?

**a.	Make a metadata.init file in data_init/climate/** 

There is an metadata.init file template here: data_init/climate/metadata_template.init

Lines 15 - 17 have already been filled in, but now it is your job to fill in the rest. 

Each line of the template file has a comment describing what is needed in each line.

Explore the precipitation file metadata to fill in lines 3 - 11

To find the information you need, you can use:

>ncdump -h data/climate/CFSR/CFSR.precip.2000-01-01.nc
>gdalinfo data/climate/CFSR/CFSR.precip.2000-01-01.nc

Or your favorite tool for looking at NetCDF file metadata (python, R, CDO)

Hint: look at the MERRA2 precipitation metadata file as an example

WBM requires precipitation inputs in units of mm/day

What are the units of this CFSR precipitation data?

You can use lines 12 and 13 to have WBM automatically do a linear unit conversion when generating binary files. 

Hint: look at the MERRA2 precipitation metadata file to see how to fill in lines 12 and 13

Save the metadata init file with a new name (for example, cfsr_precip_d.init)

The file name MUST be the same as the Code_Name field

**b.	Replace the MERRA2 precipitation metadata file with the new CFSR metadata file in test.init**

Remember: test.init is located in YOUR home directory:

>/net/nfs/rapid/data/WBM_community_workshop_2023/home/username/wbm_init/test.init


**c.	Build the binary input data, using the flags -noRun and -bldSpool**

>model/wbm.pl -rm -v -noRun -bldSpool 1 1 wbm_init/test.init

The -noRun flag means that the simulation does not start, but the binary data will get built

The -bldSpool 1 NC argument tells wbm.pl to build NetCDF files alongside the binary data, using 1 thread. You can use these NetCDF files to check that the spatial clipping, re-gridding, and unit conversions were done correctly.

You should see instructions printed to the screen on how to monitor the progress of your binary file generation, and the location of the log file.

** d. Look at the binary input data**
Notice that there are both binary (.dat) files and a NetCDF (.nc) file in spool/

>ls spool/Merrimack_stn210_Subset/cfsr_prectot_d/

There is only ONE .nc file, containing all 365 daily layers

Compare the precipitation files:
>ncview ../../data/climate/CFSR/CFSR.precip.2000-01-01.nc

>ncview spool/Merrimack_stn210_Subset/cfsr_prectot_d/2000.nc

